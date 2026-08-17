---
name: fhe-frontend
description: >-
  Conventions for building the Zama FHEVM web frontend in THIS workspace
  (VulnVault + confidential-derivatives-zama). Next.js + wagmi/viem +
  @zama-fhe/react-sdk. Use when wiring the ZamaProvider, encrypting inputs
  client-side with useEncrypt, decrypting with useUserDecrypt / useAllow /
  useIsAllowed / usePublicDecrypt, sending confidential transactions via wagmi,
  or configuring next.config.js (COOP/COEP + wagmi shims) for the SDK. Triggers
  on: Zama frontend, react-sdk, ZamaProvider, useEncrypt, useUserDecrypt,
  useAllow, usePublicDecrypt, RelayerWeb, WagmiSigner, bytesToHex, encrypted
  input UI, confidentialTransferAndCall frontend, decrypt balance.
---

# FHE frontend conventions (Zama `@zama-fhe/react-sdk`)

> ✅ **Verified:** `confidential-derivatives-zama/frontend` (`@zama-fhe/react-sdk@^3.0.0`) compiles
> and typechecks with `next build` (Next.js 15.5) — the provider wiring, SDK hook imports, the
> `wagmi/actions` shim, and the `next.config.js` COOP/COEP + webpack config in this skill all build
> against the real SDK. VulnVault (`2.5.0`) uses the same hook API surface.

The **exact** conventions used by both frontends in this workspace, extracted verbatim from
`VulnVault/frontend` and `confidential-derivatives-zama/frontend`. Match these exactly — do **not**
use the older imperative SDK API from memory.

**Both frontends use the React-hook API, not the imperative one.** There is **no** `initSDK()`, no
`createInstance(SepoliaConfig)`, no `instance.createEncryptedInput(...).add64().encrypt()`, no manual
`generateKeypair` / `createEIP712` / `instance.userDecrypt(...)` anywhere. Everything goes through
`<ZamaProvider>` + hooks (`useEncrypt`, `useUserDecrypt`, `useAllow`, `useIsAllowed`,
`usePublicDecrypt`). This holds even though VulnVault pins `2.5.0` and derivatives pins `^3.0.0`.

## Reference files (load when doing that sub-task)

- **Build & config** — `next.config.js` (COOP/COEP headers, wagmi shims), env vars, `wagmi.ts` →
  [`references/build-config.md`](references/build-config.md)
- **Hooks cookbook** — fuller encrypt / user-decrypt / public-decrypt / write examples →
  [`references/hooks-cookbook.md`](references/hooks-cookbook.md)

## 1. Stack and versions

```jsonc
// frontend/package.json
"@zama-fhe/react-sdk": "2.5.0",   // VulnVault   |  "^3.0.0" in derivatives
"@zama-fhe/sdk":       "2.5.0",   //   (transitive only — never imported directly)
"@tanstack/react-query": "^5.62.8",
"wagmi": "^2.14.0",
"viem": "^2.21.49",
"next": "^15.3.0",
"react": "^19.0.0",
```

`@zama-fhe/sdk` is a peer/transitive dep — **all imports are from `@zama-fhe/react-sdk`** and its
`@zama-fhe/react-sdk/wagmi` subpath. The relayer/gateway/ACL/KMS addresses are **not** configured in
app code — they come from the SDK's exported `SepoliaConfig`. There is **no relayer/gateway env
var**; only the RPC URL is overridable (`NEXT_PUBLIC_RPC_URL`).

## 2. Provider setup (`app/providers.tsx`)

No `initSDK`/`createInstance`. Build a `RelayerWeb` + `WagmiSigner`, hand them to `<ZamaProvider>`,
nested **inside** `WagmiProvider` → `QueryClientProvider` (it depends on both).

```ts
import { ZamaProvider, RelayerWeb, indexedDBStorage, SepoliaConfig } from '@zama-fhe/react-sdk';
import { WagmiSigner } from '@zama-fhe/react-sdk/wagmi';

const signer = useMemo(() => new WagmiSigner({ config: wagmiConfig }), []);

const relayer = useMemo(() => new RelayerWeb({
  getChainId: () => signer.getChainId(),
  transports: {
    [sepolia.id]: {
      relayerUrl: SepoliaConfig.relayerUrl,
      network: process.env.NEXT_PUBLIC_RPC_URL ?? SepoliaConfig.network,
    },
  },
}), [signer]);

return (
  <WagmiProvider config={wagmiConfig}>
    <QueryClientProvider client={queryClient}>
      <ZamaProvider relayer={relayer} signer={signer} storage={indexedDBStorage}>
        {children}
      </ZamaProvider>
    </QueryClientProvider>
  </WagmiProvider>
);
```

- `SepoliaConfig` is consumed only for `.relayerUrl` and `.network` — not passed whole to a factory.
- `signer` reads the wallet through wagmi (`WagmiSigner({ config })`), memoized as a singleton.
- `storage={indexedDBStorage}` caches the keypair + EIP-712 signature so the user isn't re-prompted.

## 3. Encrypting inputs (`useEncrypt`)

`useEncrypt()` returns a react-query mutation. Call `mutateAsync({ values, contractAddress,
userAddress })` with a **declarative `values` array** (each `{ value, type }`). It returns
`{ handles: Uint8Array[], inputProof: Uint8Array }` — **convert every handle and the proof with
`bytesToHex` from `viem`** before passing to a contract write. Multiple values in one call share one
`inputProof` and map positionally to `handles[0]`, `handles[1]`, …

```ts
import { useEncrypt } from '@zama-fhe/react-sdk';
import { bytesToHex } from 'viem';

const encrypt = useEncrypt();

const enc = await encrypt.mutateAsync({
  values: [
    { value: collateralAmount, type: 'euint64' },
    { value: isLong,           type: 'ebool'   },
  ],
  contractAddress: FUTURES_ADDRESS, // MUST be the contract the user actually calls (proof is bound to it)
  userAddress: address,
});

const encAmount = bytesToHex(enc.handles[0]!);
const encIsLong = bytesToHex(enc.handles[1]!);
const inputProof = bytesToHex(enc.inputProof);
```

- `type` strings seen: `'euint64'`, `'euint8'` (VulnVault), `'ebool'` (derivatives). `value` is a
  `bigint` for numbers, `boolean` for `ebool`.
- **`contractAddress` must be the contract that verifies the proof.** For an ERC-7984
  `confidentialTransferAndCall` deposit that is the **token** address, not the vault (the token
  verifies, then forwards the `euint64` to the vault).

## 4. Decrypting (`useUserDecrypt` + `useAllow` + `useIsAllowed`)

Private per-user decryption. No manual keypair/EIP-712/`userDecrypt` — three hooks collapse it:

```ts
import { useAllow, useIsAllowed, useUserDecrypt } from '@zama-fhe/react-sdk';

const CONTRACTS: [`0x${string}`, `0x${string}`] = [FUTURES_ADDRESS, POSITION_MANAGER_ADDRESS];
const NULL_HANDLE = '0x0000000000000000000000000000000000000000000000000000000000000000';

const { mutateAsync: allow, isPending: isAllowing } = useAllow();
const { data: isAllowed } = useIsAllowed({ contractAddresses: CONTRACTS });

const { data: decrypted, isPending: isDecrypting } = useUserDecrypt(
  { handles: [{ handle, contractAddress: FUTURES_ADDRESS }] },
  { enabled: clicked && !!isAllowed && !!handle && handle !== NULL_HANDLE },
);

const value = decrypted?.[handle]; // Record<handle, bigint> — index by the handle hex

async function reveal() {
  if (!isAllowed) await allow(CONTRACTS); // pops the EIP-712 signature ("Signing…")
  setClicked(true);
}
```

- `useAllow()` → `allow(contractAddresses[])` does the one-time EIP-712 sign (cached via
  `indexedDBStorage`). `useIsAllowed({ contractAddresses })` → boolean, whether that grant exists.
- `useUserDecrypt({ handles: [{ handle, contractAddress }] }, { enabled })` → `data` is a
  **map keyed by handle hex** → index it to get the cleartext `bigint`. Gate `enabled` on
  `isAllowed` **and** a non-null handle.
- `contractAddresses` (the allow list) may be **broader** than the per-handle `contractAddress` when
  the ciphertext is ACL-granted across several contracts (e.g. entry contract + PositionManager).
- Decode by convention: money `Number(value) / 1e6`; direction `value === 1n ? 'Long' : 'Short'`.
- Alternative ACL path (VulnVault reputation): instead of `useAllow`, an on-chain tx
  (`allowScoreDecrypt`) calls `FHE.allow(handle, msg.sender)`, then `useUserDecrypt` runs once the
  receipt confirms.

## 5. Public decryption (`usePublicDecrypt`) — derivatives only

For the request/fulfill reveal (close position), the KMS decryption is fetched **client-side** and
relayed on-chain by the user — no signature. VulnVault does **not** use this hook.

```ts
import { usePublicDecrypt } from '@zama-fhe/react-sdk';

const publicDecrypt = usePublicDecrypt();

// req = pendingCloses(requestId) → [user, positionId, price, sizeHandle, collateralHandle, isLongHandle]
const handles: `0x${string}`[] = [req[3], req[4], req[5]];
const decrypted = await publicDecrypt.mutateAsync(handles); // { abiEncodedClearValues, decryptionProof }

await writeContract(wagmiConfig, {
  address: FUTURES_ADDRESS, abi: FUTURES_ABI, functionName: 'fulfillClose',
  args: [requestId, decrypted.abiEncodedClearValues, decrypted.decryptionProof],
  gas: 5_000_000n,
});
```

- `mutateAsync(handles[])` takes a **flat array of handle hex strings** (unlike `useUserDecrypt`'s
  `{ handle, contractAddress }` objects).
- Returns `{ abiEncodedClearValues, decryptionProof }`, passed **directly** into the on-chain
  `fulfill*(requestId, bytes abiEncodedCleartexts, bytes decryptionProof)`.

## 6. Sending confidential transactions (wagmi/viem)

Two styles: the `useWriteContract().writeContractAsync` hook (most hooks) and imperative
`writeContract(wagmiConfig, {...})` / `readContract` / `waitForTransactionReceipt` from
`wagmi/actions` (multi-step flows like close).

```ts
const { writeContractAsync } = useWriteContract();

// ERC-7984 deposit: encrypt against the TOKEN, then call the token's overload with data = '0x'
const enc = await encrypt.mutateAsync({
  values: [{ value: amount, type: 'euint64' }],
  contractAddress: TOKEN_ADDRESS,
  userAddress: address,
});
await writeContractAsync({
  address: TOKEN_ADDRESS,
  abi: TOKEN_ABI,
  functionName: 'confidentialTransferAndCall',
  args: [VAULT_ADDRESS, bytesToHex(enc.handles[0]!), bytesToHex(enc.inputProof), '0x'],
  gas: 15_000_000n,
});
```

- **Every FHE-touching write hard-caps gas** because FHE verification is heavy and Sepolia's block
  limit is ~16.7M. Derivatives uses `gas: 15_000_000n` for all FHE writes; VulnVault uses
  `15_000_000n` (submitReport/approve) and `8_000_000n` (deposit). The non-FHE `fulfillClose` and
  plain `withdraw` use lower caps (`5_000_000n` / `3_000_000n`); a bare `approve` sets none.
- Reads use `useReadContract` / `useReadContracts`; confirmation via
  `useWaitForTransactionReceipt({ hash })` (hook) or `waitForTransactionReceipt(wagmiConfig, { hash })`.
- Contract-internal encryption needs no client encrypt — e.g. `mintOption(bool, uint256, uint64)`
  passes plaintext and the contract does `FHE.asEuint64` itself.

## 7. Build config (must-have — see [`references/build-config.md`](references/build-config.md))

The SDK will not work in the browser without these:

- **COOP/COEP headers on all routes** in `next.config.js` (`Cross-Origin-Opener-Policy: same-origin`,
  `Cross-Origin-Embedder-Policy: require-corp`) — enables the SharedArrayBuffer/WASM the relayer SDK
  uses. No explicit `asyncWebAssembly` flag is needed.
- **A `wagmi/actions` shim** via `NormalModuleReplacementPlugin`, scoped to imports from inside
  `@zama-fhe`, aliasing `watchConnections` → `watchConnection` (the SDK targets wagmi <2.14).
  VulnVault also shims `wagmi` itself (`useAccount` → `useConnection`) and sets node-polyfill
  `resolve.fallback` to `false` + `externals: ['pino-pretty', 'encoding']`.

## 8. Common gotchas

- **Handles are `Uint8Array`, not hex.** Forgetting `bytesToHex(enc.handles[i]!)` / `bytesToHex(
  enc.inputProof)` passes raw bytes to viem and the tx encodes wrong. Always convert.
- **`contractAddress` in `useEncrypt` must be the contract the user calls** (the proof verifier).
  For deposits that's the **token**, not the vault — wrong address → on-chain proof failure.
- **`useUserDecrypt` returns a map, not a value.** Read `decrypted?.[handle]`, and gate `enabled` on
  `isAllowed` + a non-null handle, or you fire a decrypt for `NULL_HANDLE`.
- **Skipping the build config** — missing COOP/COEP headers → the WASM/relayer fails at runtime;
  missing the wagmi shim → the app won't even build (`@zama-fhe/react-sdk/wagmi` import crashes).
- **`ZamaProvider` must be inside `WagmiProvider` + `QueryClientProvider`** — it depends on both.
- **`usePublicDecrypt` is client-driven KMS** — the user pays gas to relay `fulfill*`. Only the
  derivatives repo does this; VulnVault has no client public-decrypt.
- **AES/RSA report decryption ≠ FHE.** VulnVault's `useAdminDecrypt`/`useReporterDecrypt` use Web
  Crypto (`lib/encryption.ts`) for the `bytes` payload layer, orthogonal to the `@zama-fhe` hooks.

## 9. Checklist for new frontend FHE work

- [ ] `<ZamaProvider relayer={new RelayerWeb(...)} signer={new WagmiSigner(...)} storage={indexedDBStorage}>`
      nested inside `WagmiProvider` + `QueryClientProvider`; relayer from `SepoliaConfig.relayerUrl`.
- [ ] Encrypt with `useEncrypt().mutateAsync({ values:[{value,type}], contractAddress, userAddress })`;
      `bytesToHex` every `handles[i]` and `inputProof`; `contractAddress` = the proof verifier.
- [ ] Decrypt with `useAllow` (EIP-712) + `useIsAllowed({contractAddresses})` +
      `useUserDecrypt({handles:[{handle,contractAddress}]},{enabled})`; read `data?.[handle]`.
- [ ] Public reveal (if request/fulfill): `usePublicDecrypt().mutateAsync(handles[])` →
      `{abiEncodedClearValues, decryptionProof}` into the on-chain `fulfill*`.
- [ ] FHE writes hard-cap `gas` (15_000_000n); deposits call the token's `confidentialTransferAndCall`
      with `data='0x'`, encrypted against the token.
- [ ] `next.config.js`: COOP/COEP headers + the `@zama-fhe`-scoped `wagmi/actions` shim (see reference).
