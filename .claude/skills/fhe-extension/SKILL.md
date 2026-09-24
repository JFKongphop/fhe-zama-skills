---
name: fhe-extension
description: >-
  Conventions for building the Zama FHE wallet as a Chromium (Manifest V3)
  browser extension in THIS workspace (confidential-4337-wallet). React + Vite,
  four separate builds (side-panel app, background service-worker, MAIN-world
  inpage provider, ISOLATED-world content script), a self-custodial keyring in
  the service worker, an EIP-1193/EIP-6963 provider bridge, and — the part that
  differs most from a normal web app — running the Zama Relayer SDK under the
  MV3 CSP via the packaged single-threaded UMD build. Use when adding or
  changing anything MV3-specific: manifest, vite build configs, background
  service worker + keyring, chrome.storage, the inpage/inject/background message
  bridge, window.ethereum injection, the @zama-fhe/react-sdk shim/alias,
  chrome.runtime.getURL SDK loading, initSDK({thread:0}), the side-panel
  provider tree, or packaging for the Chrome Web Store. Triggers on: MV3,
  manifest v3, service worker, chrome.runtime, chrome.storage, content script,
  inpage provider, window.ethereum, EIP-6963, side panel, keyring, background.js,
  relayer-sdk-js.umd.cjs, wasm-unsafe-eval, extension CSP, HashRouter, packaging
  extension, load unpacked.
---

# FHE browser-extension conventions (Chromium MV3 + Zama)

The **exact** conventions used by `confidential-4337-wallet` — a Manifest V3 wallet that runs the
Zama FHE stack **inside** a browser extension. This is the sibling of the `fhe-frontend` skill:
`fhe-frontend` covers a **Next.js web app** using the `@zama-fhe/react-sdk` worker+WASM path;
this skill covers what changes when the same UI ships as an **MV3 extension**, where that upstream
path is blocked by CSP and almost every browser-facing assumption is different.

> **Why a separate skill.** In a normal web app the SDK spins up a Web Worker that `importScripts`
> from `cdn.zama.org`. The MV3 CSP (`script-src 'self'`) blocks that outright — it fails silently
> and balances never decrypt. The extension solves this by aliasing `@zama-fhe/react-sdk` to a local
> shim that loads the **single-threaded UMD** relayer bundle packaged as an extension asset. If you
> reach for the react-sdk hooks/provider from memory here, you will ship a wallet that can't decrypt.

## What differs from a normal web app (read this first)

| Concern | Normal web app (`fhe-frontend`) | This MV3 extension |
|---|---|---|
| FHE SDK | `@zama-fhe/react-sdk` `RelayerWeb` + worker + WASM | UMD `relayer-sdk-js.umd.cjs` via `chrome.runtime.getURL`, `initSDK({thread:0})`; react-sdk **aliased** to `src/zama/shim.tsx` |
| Provider/signer | `WagmiSigner`/`RelayerWeb` from the real SDK | local `src/zama/wagmi.ts` `WagmiSigner` + local `shim.tsx` `ZamaProvider` (no `RelayerWeb`/`indexedDBStorage`) |
| Build | one Next.js build | **four** Vite builds (app, background, inpage, inject) |
| Router | Next.js / `BrowserRouter` | `HashRouter` (path routing breaks under `chrome-extension://`) |
| Keys / wallet | external wallet via `injected()`/WalletConnect | **self-custodial keyring in the service worker**; wagmi's only connector is an internal provider |
| Config headers | COOP/COEP in `next.config.js` | `content_security_policy` in `manifest.json`; assets in `web_accessible_resources` |
| Storage | browser/localStorage | `chrome.storage.local` (encrypted vault) + `chrome.storage.session` (worker rehydrate); localStorage only for UI feeds |

## Reference files (load when doing that sub-task)

- **Build & manifest** — the four Vite configs, shared aliases/plugins, `manifest.json` (CSP,
  `web_accessible_resources`, `side_panel`, content scripts), tsconfig `paths`, packaging →
  [`references/build-and-manifest.md`](references/build-and-manifest.md)
- **Packaged SDK assets** — the UMD relayer + TFHE/KMS WASM (5.9 MB) vendored for scaffolding a new
  extension, pinned to `@zama-fhe/sdk@2.5.0` with checksums →
  [`assets/README.md`](assets/README.md)
- **Provider bridge & keyring** — inpage ↔ inject ↔ background message protocol, `window.ethereum` +
  EIP-6963, the service-worker keyring + crypto + approval flow →
  [`references/provider-bridge.md`](references/provider-bridge.md)

## 1. Stack and versions

```jsonc
// package.json  — "type": "module"
"@zama-fhe/react-sdk": "2.5.0",   // installed but ALIASED away in the ext build (types only)
"@zama-fhe/sdk":       "2.5.0",   // WASM/UMD source must match public/*.wasm + umd.cjs
"abstractionkit":      "^0.4.1",  // ERC-4337 Safe account + Pimlico paymaster
"ethers":              "^6.11.1", // keyring signers (background only)
"wagmi":               "^2.11.0", "viem": "^2.17.0",
"react":               "^18.3.1", "react-router-dom": "^6.24.0",
// dev: "@types/chrome", "vite": "^5.3.4", "terser", "tailwindcss"
```

Node 20+, pnpm 9+. `@zama-fhe/react-sdk` is a dependency for its **types only** — every import of it
is redirected to the local shim by the Vite alias + tsconfig `paths` (see §3).

## 2. The four builds — always run the full sequence

An MV3 extension is not one bundle. Each entry has different runtime semantics (ES module SW,
IIFE content scripts, an HTML app), so each gets its own Vite config sharing one `resolve`/`define`:

```jsonc
// package.json scripts
"build:app":        "vite build",                              // side-panel React app → build/  (COPIES public/)
"build:background": "vite build -c vite.config.background.ts", // service worker  → build/static/js/background.js  (ES module)
"build:inpage":     "vite build -c vite.config.inpage.ts",     // MAIN-world provider → inpage.js  (IIFE)
"build:inject":     "vite build -c vite.config.inject.ts",     // content script     → inject.js  (IIFE)
"build":            "pnpm build:app && pnpm build:background && pnpm build:inpage && pnpm build:inject",
```

- **Only `build:app` empties `build/` and copies `public/`** (`vite.config.ts` has `outDir:"build"`;
  the other three set `publicDir:false`, `emptyOutDir:false`, `outDir:"build/static/js"`). The three
  after it re-add their scripts **without** wiping. **Never run `build:app` alone** to ship — it
  deletes `background.js`/`inpage.js`/`inject.js`. Always run the full `pnpm build`.
- Background = `lib.formats:["es"]` (`manifest` sets `"type":"module"`). Inpage/inject =
  `lib.formats:["iife"]` with `output.extend:true` (classic scripts, no ES-module semantics —
  they are injected via `<script src>` / loaded as a content script).
- **`terser` with `keep_classnames:true, keep_fnames:true`** on every build — ethers and the relayer
  SDK rely on class/function names surviving minification.
- Full config details (the wagmi-compat plugin, aliases, `define:{global:"globalThis"}`) →
  [`references/build-and-manifest.md`](references/build-and-manifest.md).

## 3. FHE under MV3 — the core deviation

The extension **aliases the whole react-sdk** to local files, in both Vite and tsconfig. The
`/wagmi` subpath entry MUST come first (first match wins):

```ts
// vite.config.ts  resolve.alias   (and mirrored in tsconfig.json "paths")
"@zama-fhe/react-sdk/wagmi": path.resolve(__dirname, "src/zama/wagmi.ts"),
"@zama-fhe/react-sdk":       path.resolve(__dirname, "src/zama/shim.tsx"),
"@zhieldwrap/core":          path.resolve(__dirname, "core/index.ts"),
"@web":                      path.resolve(__dirname, "web"),
```

`src/zama/fhevm.ts` is the engine. It does **not** import the SDK — it loads the packaged UMD bundle
by injecting a `<script>` whose `src` is `chrome.runtime.getURL("relayer-sdk-js.umd.cjs")`, reads it
off `window.relayerSDK`, then:

```ts
await sdk.initSDK({ thread: 0 });                 // MUST be single-threaded (see below)
return sdk.createInstance({ ...sdk.SepoliaConfig, network: jsonRpcProvider() });
```

- **`initSDK({ thread: 0 })` is mandatory.** The default spawns wasm-bindgen rayon workers that hang
  under the side-panel CSP (`worker-src 'self'`, no cross-origin isolation). `thread:0` skips them.
- **`network` is a `fetch`-based JSON-RPC object**, not a wallet provider — `createInstance` calls
  read-only methods (`eip712Domain()` etc.) and there's no injected provider in the side panel.
- The UMD file + `tfhe_bg.wasm` + `kms_lib_bg.wasm` live in `public/` and **must be listed in
  `web_accessible_resources`** and **must match `@zama-fhe/sdk`'s version** in `package.json`.
- `src/zama/shim.tsx` re-implements the hook surface the shared `web/` pages import
  (`ZamaProvider`, `useEncrypt`, `useUserDecrypt`, `usePublicDecrypt`) **plus** `useDecryptBalanceAs`
  (delegated reveal), all backed by `fhevm.ts`. It exports inert `RelayerWeb`/`indexedDBStorage`/
  `SepoliaConfig` only so `providers.tsx` still imports cleanly. Handles come back as `0x` hex here
  (the engine `toHex`-es them), unlike the real SDK's `Uint8Array` — do **not** re-`bytesToHex`.
- `src/zama/wagmi.ts` `WagmiSigner.signTypedData` strips `EIP712Domain` from `types` and calls
  `wagmi/actions.signTypedData` → the internal provider → the keyring, which **auto-approves**
  `eth_signTypedData_v4` so the multi-signature decrypt flow has no popup.

## 4. Side-panel wiring (the React app)

```
index.html → src/main.tsx
  HashRouter → ExtensionProviders → WalletGate → <App/> (from @web/App)
```

`src/main.tsx` uses **`HashRouter`** (history routing 404s under `chrome-extension://`).
`src/providers.tsx` nests `WagmiProvider(wagmiConfig)` → `QueryClientProvider` →
`ZamaProvider signer={new WagmiSigner({config: wagmiConfig})}` (the local shim's provider; no
`relayer`/`storage`). The wagmi config's **only connector is the internal keyring provider**:

```ts
// src/wallet/wagmi.config.ts
export const keyringConnector = injected({
  shimDisconnect: false,
  target: () => ({ id: "zhieldwrap", name: "ZhieldWrap", provider: internalProvider as never }),
});
export const wagmiConfig = createConfig({
  chains: [sepolia],
  connectors: [keyringConnector],
  transports: { [sepolia.id]: http("https://ethereum-sepolia-rpc.publicnode.com") },
});
```

`internalProvider.request()` just forwards `{type:"EIP1193", method, params}` to the background via
the typed `send()` helper in `src/wallet/messaging.ts` (every message is tagged `{scope:"zw"}`). So
all of wagmi — and the FHE `WagmiSigner` — routes through the service-worker keyring; **no private
key ever enters the side panel or a web page**.

## 5. Gasless ERC-4337 (abstractionkit)

`web/hooks/useSmartAccount.ts` drives a Safe smart account (EntryPoint v0.7) whose **owner is the
keyring EOA** — a **different address** that holds the tokens and executes every op:

- `smartAccountAddress = SafeAccountV0_3_0.createAccountAddress([eoa])`.
- **`ensureDeployed()` first**: if the SA has no bytecode, deploy it with one **plain tx**
  (`initializeNewAccount(...).factoryData`) before any UserOp — strict bundlers reject deploy
  `initCode` inside a UserOp (**AA13**).
- Build → `Erc7677Paymaster.createPaymasterUserOperation` (Pimlico sponsorship) → sign the `SafeOp`
  EIP-712 via `wagmi/actions.signTypedData` (keyring, auto-approved) → `account.sendUserOperation`.
- All 4337/paymaster/gas config comes from `core/aa.ts` reading `import.meta.env.VITE_*` with
  **static access only** — a dynamic key or `as any` cast returns empty at build time and silently
  disables every gasless button.

## 6. Common gotchas

- **Shipping after `build:app` only** → `background.js`/`inpage.js`/`inject.js` are gone; the wallet
  loads but is inert. Always run the full `pnpm build`.
- **Forgetting `initSDK({thread:0})`** → the SDK hangs under CSP and decryption never resolves, with
  no error. Single-threaded is not optional here.
- **Loading the SDK any way other than `chrome.runtime.getURL` + `web_accessible_resources`** → CSP
  blocks it. No CDN, no bundling the worker build.
- **Using `BrowserRouter`** → blank page under `chrome-extension://`. Use `HashRouter`.
- **Re-`bytesToHex`-ing handles** — the local engine already returns `0x` hex (unlike the real SDK).
- **Path routing / absolute asset paths** — assets emit under `static/`; reference via the manifest
  and `chrome.runtime.getURL`, never `/absolute` paths.
- **Adding a `web_accessible_resource` and forgetting the version match** — `public/*.wasm` and the
  UMD bundle must track `@zama-fhe/sdk` in `package.json`, or encryption breaks at runtime.
- **Expecting `eth_signTypedData_*` to prompt** — it's auto-approved for the wallet's **own** side
  panel (to keep FHE/UserOp signing smooth). External-dApp `EXT_SIGN`/`EXT_SEND_TX` **always**
  prompt via `ApprovalOverlay` (see the provider-bridge reference).
- **Assuming the service worker keeps state** — MV3 kills it; the keyring rehydrates the unlocked
  session from `chrome.storage.session` (`ensureSession()`), never from `local` in cleartext.

## 7. Checklist for new extension work

- [ ] New browser-facing script? Decide its world (MAIN inpage / ISOLATED content / SW / app) and
      add/keep its Vite config; ship with the **full `pnpm build`**, never `build:app` alone.
- [ ] FHE goes through `src/zama/shim.tsx` + `fhevm.ts` (UMD via `chrome.runtime.getURL`,
      `initSDK({thread:0})`), **not** `@zama-fhe/react-sdk` directly; keep the alias order (`/wagmi` first).
- [ ] New packaged asset the page/SDK needs? Add it to `public/` **and** `web_accessible_resources`.
- [ ] Manifest CSP stays `script-src 'self' 'wasm-unsafe-eval'; object-src 'self'; worker-src 'self'`.
- [ ] Secrets stay in the service worker (`chrome.storage.local` encrypted + `session` rehydrate);
      the side panel and page get addresses/results only, never keys.
- [ ] Side-panel routing is `HashRouter`; wagmi's connector is the internal keyring provider.
- [ ] Gasless op? `useSmartAccount().sendTransactions([...])` — `ensureDeployed` first (AA13),
      paymaster-sponsored, `SafeOp` signed by the keyring.
- [ ] Package with `pnpm package` (`--cws` strips `key`/`update_url`) — see the build reference.
