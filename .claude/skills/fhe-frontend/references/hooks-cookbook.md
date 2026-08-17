# Hooks cookbook — encrypt, decrypt, write

Fuller verbatim-style examples backing `SKILL.md` §3–§6. All from `VulnVault/frontend` and
`confidential-derivatives-zama/frontend`.

## Encrypt — single value (`euint64` deposit)

```ts
import { useEncrypt } from '@zama-fhe/react-sdk';
import { bytesToHex } from 'viem';

const encrypt = useEncrypt();

const enc = await encrypt.mutateAsync({
  values: [{ value: amountMicro, type: 'euint64' as const }],
  contractAddress: CONTRACTS.CONFIDENTIAL_TOKEN, // token = proof verifier
  userAddress: address,
});
const encAmount  = bytesToHex(enc.handles[0]!);
const inputProof = bytesToHex(enc.inputProof);
```

## Encrypt — multiple values (one shared proof)

VulnVault (`euint8` × 2 — impact + severity):

```ts
const enc = await encrypt.mutateAsync({
  values: [
    { value: BigInt(params.impactType), type: 'euint8' as const },
    { value: BigInt(params.severity),   type: 'euint8' as const },
  ],
  contractAddress: CONTRACTS.BUG_BOUNTY_PROGRAM,
  userAddress: address,
});
const encryptedImpact   = bytesToHex(enc.handles[0]!);
const encryptedSeverity = bytesToHex(enc.handles[1]!);
const inputProof        = bytesToHex(enc.inputProof);
```

derivatives (`euint64` + `ebool` — collateral + direction):

```ts
const enc = await encrypt.mutateAsync({
  values: [
    { value: collateralAmount, type: 'euint64' },
    { value: isLong,           type: 'ebool'   },
  ],
  contractAddress: FUTURES_ADDRESS,
  userAddress: address,
});
const encAmount  = bytesToHex(enc.handles[0]!);
const encIsLong  = bytesToHex(enc.handles[1]!);
const inputProof = bytesToHex(enc.inputProof);
```

derivatives (`euint64` × 2 + `ebool` — limit order): three handles, `handles[0..2]`, one proof.

## Write with encrypted args

Hook style (`useWriteContract`) — openPosition:

```ts
const { writeContractAsync, isPending: isWriting } = useWriteContract();

await writeContractAsync({
  address: FUTURES_ADDRESS,
  abi: FUTURES_ABI,
  functionName: 'openPosition',
  args: [encAmount, inputProof, leverage, encIsLong],
  gas: 15_000_000n,
});
```

ERC-7984 deposit — the token's `confidentialTransferAndCall(to, encAmount, inputProof, data)` with
`data = '0x'`:

```ts
await writeContractAsync({
  address: TOKEN_ADDRESS,
  abi: TOKEN_ABI,
  functionName: 'confidentialTransferAndCall',
  args: [VAULT_ADDRESS, bytesToHex(enc.handles[0]!), bytesToHex(enc.inputProof), '0x'],
  gas: 15_000_000n, // VulnVault deposit uses 8_000_000n
});
```

Confirmation:

```ts
const { writeContract, data: txHash } = useWriteContract();
const { isLoading: isTxPending, isSuccess } = useWaitForTransactionReceipt({ hash: txHash });
```

## User decrypt — component pattern

```ts
import { useAllow, useIsAllowed, useUserDecrypt } from '@zama-fhe/react-sdk';

const CONTRACTS: [`0x${string}`, `0x${string}`] = [FUTURES_ADDRESS, POSITION_MANAGER_ADDRESS];
const NULL_HANDLE = '0x0000000000000000000000000000000000000000000000000000000000000000';

const [clicked, setClicked] = useState(false);
const { mutateAsync: allow, isPending: isAllowing } = useAllow();
const { data: isAllowed } = useIsAllowed({ contractAddresses: CONTRACTS });

const { data: decrypted, isPending: isDecrypting, isError, error } = useUserDecrypt(
  { handles: [{ handle, contractAddress: FUTURES_ADDRESS }] },
  { enabled: clicked && !!isAllowed && !!handle && handle !== NULL_HANDLE },
);

const value = decrypted?.[handle]; // bigint

async function handleClick() {
  if (!isAllowed) await allow(CONTRACTS).catch(() => {});
  setClicked(true);
}
```

Notes:
- `contractAddresses` (the allow list) can be broader than the per-handle `contractAddress` when the
  ciphertext is ACL-granted across several contracts. `DecryptBalance` uses a single-element tuple
  `[COLLATERAL_ADDRESS]`; `DecryptCollateral`/`DecryptDirection` use `[FUTURES, POSITION_MANAGER]`.
- Decode: `Number(value) / 1e6` for 6-dec money; `value === 1n ? 'Long' : 'Short'` for direction.

## User decrypt — on-chain ACL variant (VulnVault reputation)

Instead of `useAllow`, grant ACL with an on-chain tx that calls `FHE.allow(handle, msg.sender)`,
then run `useUserDecrypt` once the receipt confirms:

```ts
await writeContractAsync({
  address: CONTRACTS.WHITEHAT_REPUTATION,
  abi: WHITEHAT_REPUTATION_ABI,
  functionName: 'allowScoreDecrypt',
  args: [commitment],
});
// ...await useWaitForTransactionReceipt → allowConfirmed
const scoreDecrypt = useUserDecrypt(
  { handles: scoreHandle ? [{ handle: scoreHandle, contractAddress: CONTRACTS.WHITEHAT_REPUTATION }] : [] },
  { enabled: !!scoreHandle && allowConfirmed },
);
const score = scoreHandle && scoreDecrypt.data ? (scoreDecrypt.data[scoreHandle] as bigint) : null;
```

## Public decrypt — request/fulfill (derivatives only)

```ts
import { usePublicDecrypt } from '@zama-fhe/react-sdk';
import { writeContract, readContract, waitForTransactionReceipt } from 'wagmi/actions';

const publicDecrypt = usePublicDecrypt();

// 1) request on-chain
const closeTxHash = await writeContract(wagmiConfig, {
  address: FUTURES_ADDRESS, abi: FUTURES_ABI, functionName: 'closePosition',
  args: [BigInt(positionId)], gas: 15_000_000n,
});
await waitForTransactionReceipt(wagmiConfig, { hash: closeTxHash });

// 2) read pending handles
const reqRaw = await readContract(wagmiConfig, {
  address: FUTURES_ADDRESS, abi: FUTURES_ABI, functionName: 'pendingCloses', args: [requestId],
}) as unknown as [string, bigint, bigint, `0x${string}`, `0x${string}`, `0x${string}`];
const handles: `0x${string}`[] = [reqRaw[3], reqRaw[4], reqRaw[5]];

// 3) KMS public decrypt (no signature) + relay on-chain
const decrypted = await publicDecrypt.mutateAsync(handles); // { abiEncodedClearValues, decryptionProof }
const fulfillHash = await writeContract(wagmiConfig, {
  address: FUTURES_ADDRESS, abi: FUTURES_ABI, functionName: 'fulfillClose',
  args: [requestId, decrypted.abiEncodedClearValues, decrypted.decryptionProof], gas: 5_000_000n,
});
await waitForTransactionReceipt(wagmiConfig, { hash: fulfillHash });
```

## Not FHE — the AES/RSA report layer (VulnVault)

`useAdminDecrypt` / `useReporterDecrypt` do **not** touch `@zama-fhe`. They decrypt the `bytes`
payload fields with Web Crypto (`lib/encryption.ts`): admin uses RSA-OAEP → AES-256-GCM; reporter
re-derives the AES key from a `personal_sign` signature over
`'VulnVault: Authorize report encryption key access'`. Ciphertext is read with `useReadContract`.
Keep this mental model separate from the FHE `euint*` handle flow.
