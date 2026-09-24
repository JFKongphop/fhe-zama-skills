# Provider bridge & keyring reference

How a dApp's `window.ethereum` call reaches the keys, and how the keys are stored. Extracted
verbatim from `confidential-4337-wallet`. There are **two** provider paths:

1. **Side panel (the wallet's own UI)** → `internalProvider` → background (`EIP1193`).
2. **External dApp web page** → `inpage` (MAIN world) → `inject` (content script, ISOLATED world) →
   background (`EXT_*`).

Path 1 auto-approves typed-data signing (smooth FHE/UserOp UX). Path 2 **always prompts**.

## 1. Three worlds, one keyring

```
Browser tab (dApp)                       Extension side panel (index.html)
┌───────────────────────────┐           ┌───────────────────────────────┐
│ inpage.js  (MAIN world)    │           │ internalProvider (wagmi target)│
│  window.ethereum, EIP-6963 │           │  request → send({EIP1193})     │
└─────────────┬─────────────┘           └───────────────┬───────────────┘
      window.postMessage (i_*)                  chrome.runtime.sendMessage
┌─────────────▼─────────────┐                           │ {scope:"zw"}
│ inject.js  (ISOLATED world)│                           │
│  bridges page ↔ runtime    │                           │
└─────────────┬─────────────┘                           │
   chrome.runtime.sendMessage (EXT_*)                    │
┌─────────────▼───────────────────────────────────────▼─┐
│ background.js  (MV3 service worker)                     │
│  onMessage router (scope:"zw") · keyring · crypto       │
│  EIP1193 (side panel)   EXT_RPC/EXT_SIGN/EXT_SEND_TX    │
└────────────────────────────────────────────────────────┘
```

Every message carries `{ scope: "zw" }`; the background ignores anything else. All async handlers
`return true` and call `sendResponse({ ok, result | error, code })`.

## 2. `inpage.ts` — MAIN world, what the dApp sees

- A tiny hand-rolled `Emitter` (no bundled node `events`); `class ZhieldWrapProvider` with
  `isZhieldWrap = true` **and** `isMetaMask = true` (dApp compat), `request()` → `send()`.
- Signing (`personal_sign`, `eth_sign`, `eth_signTypedData*`) and `eth_sendTransaction` are queued
  in `pendingSig`/`pendingTx` maps keyed by a generated id and posted as `i_signatureRequest` /
  `i_sendTransaction`. **Everything else** (`eth_call`, `eth_getBalance`, logs, …) → `i_rpcRequest`
  (30s timeout). Chain methods are answered locally: `eth_chainId → 0xaa36a7`, Sepolia-only;
  `wallet_switchEthereumChain` to any other chain rejects `4902`.
- Sets `window.ethereum` (delete-then-assign, `defineProperty` fallback) and announces **EIP-6963**
  (`name:"Confidential 4337 Wallet"`, `rdns:"com.zhieldwrap"`, a stable per-session `uuid`) on load
  and on `eip6963:requestProvider`.
- Rejections map `/reject|denied|cancel/i` → error `code 4001`.

## 3. `inject.ts` — ISOLATED world content script (`document_start`)

- Injects `inpage.js` into the MAIN world via `<script src=chrome.runtime.getURL("static/js/inpage.js")>`,
  then removes the tag and posts `{type:"init", msg:{address, chainId}}` (address from
  `EXT_GET_ACCOUNT`, works even while locked → may be `null`).
- Bridges page → background: `i_sendTransaction → EXT_SEND_TX`, `i_signatureRequest → EXT_SIGN`,
  `i_rpcRequest → EXT_RPC`, attaching `origin` + `favicon`, and posts the result back
  (`sendTransactionResult` / `signatureRequestResult` / `rpcResponse`).
- Bridges background → page: relays `EXT_ACCOUNT_CHANGED` as an `accountsChanged` postMessage.
- **Forwards only provider requests** — never wallet-internal events — so a malicious dApp can't
  eavesdrop on unrelated wallet activity.

## 4. `background.ts` — the service worker router

Two request families in one `chrome.runtime.onMessage` listener:

**Wallet control (from the side panel):** `STATUS`, `CREATE`, `IMPORT`, `IMPORT_PK`, `UNLOCK`,
`LOCK`, `RESET`, `ADD_ACCOUNT`, `SET_ACTIVE`, `REVEAL_SEED`, `APPROVE`/`REJECT`.

**`EIP1193` (side panel's internal provider):**
- `eth_sendTransaction`, `personal_sign`, `eth_sign` → `requestApproval(...)` (broadcasts
  `APPROVAL_REQUEST` to the panel; fails **closed** if nothing is listening).
- **`eth_signTypedData*` is AUTO-APPROVED** (no prompt) — the FHE decrypt flow signs several
  EIP-712 authorizations per action, and UserOps are `SafeOp` typed-data; prompting would wreck UX.
- default → `rpcCall()` (read-only proxy to Sepolia).

**External dApp (`EXT_*`):** `EXT_GET_ACCOUNT`, `EXT_RPC` (proxy), `EXT_SIGN`, `EXT_SEND_TX`.
`EXT_SIGN`/`EXT_SEND_TX` **always** `requestApproval` — **including typed data** — carry
`origin`/`favicon`, call `extRequireUnlocked()` and `tryOpenPanel()` first, and are rendered by
`wallet/ApprovalOverlay.tsx`. Account changes broadcast to every tab via `broadcastAccountChanged`.

> The asymmetry is deliberate: the wallet trusts its **own** side panel enough to auto-approve typed
> data; an external page never gets that. Preserve it when adding methods.

## 5. Keyring (`src/chrome/keyring.ts`) — background only

- Two account types: `"seed"` (BIP-39/44 HD, `m/44'/60'/0'/0/i`, via ethers `HDNodeWallet`) and
  `"pk"` (imported raw key, via `Wallet`). Signers live in an in-memory `session.wallets` map.
- Persistence in **`chrome.storage.local`**: `zw.vault` (encrypted mnemonic), `zw.pk.<addr>`
  (encrypted per imported key), `zw.accounts` (metadata, **no secrets**), `zw.active`.
- **`chrome.storage.session`** (`zw.session`, RAM-only) holds the decrypted `{mnemonic, password}`
  so a **restarted MV3 worker rehydrates without re-prompting** — `ensureSession()` runs before any
  unlock check (`ensureUnlocked()`) or signing. `lock()`/`reset()` clear it.
- Signers: `ethSendTransaction`, `personalSign` (hex → `getBytes`), `signTypedDataV4` (parses JSON,
  **strips `EIP712Domain`** from `types` before `w.signTypedData`).
- Secrets never leave the worker except `revealSeed(password)`, which re-decrypts the vault (throws
  on wrong password). The UI/page only ever receive addresses and results.

## 6. Vault crypto (`src/chrome/crypto.ts`)

PBKDF2-SHA256 **600 000 iterations** → AES-256-GCM via `crypto.subtle`. `encryptString`/
`decryptString` produce/consume `Vault { v:1, salt, iv, ct }` (all base64). Fresh 16-byte salt +
12-byte IV per encryption. Plaintext (the mnemonic / pk) is **never** written to storage or sent to
the UI in cleartext.

## 7. Side-panel messaging (`src/wallet/messaging.ts`)

`send<T>(msg)` wraps `chrome.runtime.sendMessage({scope:"zw", ...msg})` in a promise, rejecting on
`chrome.runtime.lastError`, missing response, or `!resp.ok` (preserving `resp.code`). The typed
`wallet.*` object (`status/create/import/importPk/unlock/lock/reset/addAccount/setActive/
revealSeed/approve/reject`) is the only API the UI uses to reach the keyring. `internalProvider`
(the wagmi connector target) uses the same `send()` with `{type:"EIP1193", method, params}`.
