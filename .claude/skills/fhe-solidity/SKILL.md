---
name: fhe-solidity
description: >-
  Full conventions for writing Zama FHEVM confidential Solidity in THIS
  workspace (VulnVault + confidential-derivatives-zama). Use when adding or
  reviewing Solidity that handles encrypted values (euint*/ebool), wiring ACL
  permissions after producing a ciphertext, writing branch-free encrypted
  logic, integrating ERC-7984 confidential tokens, building the async
  public-decryption request/fulfill flow, or writing Hardhat tests that create
  encrypted inputs and decrypt results. Triggers on: FHE, FHEVM, Zama, euint,
  ebool, encrypted amount, fromExternal, allowThis, allowTransient,
  makePubliclyDecryptable, checkSignatures, ERC7984, confidentialTransfer,
  onConfidentialTransferReceived, createEncryptedInput.
---

# FHE Solidity conventions (Zama FHEVM)

The **exact** conventions used in this workspace, extracted verbatim from `VulnVault` and
`confidential-derivatives-zama`. Match these names exactly — do **not** substitute API names from
memory. In particular this workspace:

- uses `ZamaEthereumConfig`, **never** `SepoliaConfig`;
- uses `FHE.*` from `@fhevm/solidity/lib/FHE.sol`, **never** `TFHE.*`;
- does **not** use a gateway `FHE.requestDecryption` / `onlyGateway` callback — it uses
  `makePubliclyDecryptable` + off-chain `publicDecrypt` + on-chain `FHE.checkSignatures`;
- does **not** use `FHE.isSenderAllowed` — access control is plaintext `require`/modifiers.

## Reference files (load when doing that sub-task)

This file is the core. For the three code-heavy areas, read the matching reference:

- **ERC-7984 confidential tokens** (receiver callback, transfers, wrappers, mocks, deposit flow) →
  [`references/erc7984-tokens.md`](references/erc7984-tokens.md)
- **Async decryption** (Form A reveal, Form B request/fulfill + `checkSignatures`, relayer) →
  [`references/async-decryption.md`](references/async-decryption.md)
- **Testing** (encrypted inputs, token funding, decryption, driving the callback) →
  [`references/testing.md`](references/testing.md)

## 1. Packages, versions, config

Both repos pin the same FHE stack (`package.json`):

```jsonc
"@fhevm/solidity": "^0.11.1",                 // Solidity lib + config
"@fhevm/hardhat-plugin": "^0.4.2",            // `fhevm` test object + FhevmType
"@fhevm/mock-utils": "^0.4.2",
"@openzeppelin/confidential-contracts": "^0.4.0", // ERC-7984 (NOT contracts-confidential)
"@zama-fhe/oracle-solidity": "0.2.0",
"@zama-fhe/relayer-sdk": "^0.4.1",
```

Hardhat: `import "@fhevm/hardhat-plugin";` is line 1 of `hardhat.config.ts`. Solidity `0.8.30`,
`viaIR: true`, `evmVersion: "cancun"`. Networks: `hardhat`/`anvil` (31337), `sepolia` (11155111).
The Zama gateway/KMS wiring comes from the plugin + the on-chain `ZamaEthereumConfig` base contract —
there is **no `ZamaConfig` reference in `hardhat.config.ts`**.

## 2. Imports and contract setup

Import only the symbols you use; encrypted types come from the same path as `FHE`.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {FHE, euint64, ebool, externalEuint64, externalEbool} from "@fhevm/solidity/lib/FHE.sol";
import {ZamaEthereumConfig} from "@fhevm/solidity/config/ZamaConfig.sol";

contract MyVault is ZamaEthereumConfig {
    // ...
}
```

- **Library path:** `@fhevm/solidity/lib/FHE.sol`. **Config:** `ZamaEthereumConfig` from
  `@fhevm/solidity/config/ZamaConfig.sol`.
- **Every contract that holds or produces a ciphertext inherits `ZamaEthereumConfig`** (e.g.
  `contract Collateral is ZamaEthereumConfig, IERC7984Receiver`). Plaintext-only contracts
  (`PricingEngine`, `OracleIntegration`, pure verifiers) do **not** inherit it.
- **Interfaces** import only the encrypted *types*, never `FHE`.

## 3. Encrypted types in use

| Type | Used for |
| --- | --- |
| `euint64` | Default for amounts / balances / prices / P&L / collateral / size / premium / strike |
| `euint32` | Reputation scores; the `FHECounter` counter |
| `euint8`  | Small enums — votes, severity, impact type |
| `ebool`   | Comparison results and encrypted flags (`isLong`, `isCall`, success) |
| `externalEuint64` / `externalEuint32` / `externalEuint8` / `externalEbool` | **Function-parameter** types for encrypted inputs from a caller |

Not used anywhere: `eaddress`, `euint16`, `euint128`, `euint256`. Default to `euint64` for a new
numeric value unless there's a reason to narrow it. Handles are stored/emitted as `bytes32` by
unwrapping: `euint64.unwrap(x)`, `ebool.unwrap(b)`, `euint8.unwrap(v)`, `euint32.unwrap(c)`.

## 4. Complete `FHE.*` inventory (only these are used)

Do not reach for an API outside this set — if you think you need one, reconsider the design (this
workspace does plaintext math after decryption instead of encrypted division, and clamps with
`select` instead of `min`/`max`).

- **Convert input:** `FHE.fromExternal(externalHandle, inputProof)`
- **Literals / casts:** `FHE.asEuint64(x)`, `FHE.asEuint32(x)`, `FHE.asEuint8(x)`, `FHE.asEbool(bool)`
- **Arithmetic:** `FHE.add`, `FHE.sub`, `FHE.mul`  *(no `div`, `rem`, `min`, `max`, `neg`)*
- **Comparison:** `FHE.eq`, `FHE.lt`, `FHE.le`, `FHE.gt`, `FHE.ge`  *(no `ne`)*
- **Boolean:** `FHE.or`  *(no `and`, `not`, `xor`)*
- **Branch:** `FHE.select(cond, ifTrue, ifFalse)`
- **State guard:** `FHE.isInitialized(x)`  *(plus raw sentinel `euint64.unwrap(x) == bytes32(0)`)*
- **ACL:** `FHE.allowThis`, `FHE.allow`, `FHE.allowTransient`, `FHE.makePubliclyDecryptable`
- **Decryption verify (callback):** `FHE.checkSignatures(handles, abiEncodedCleartexts, decryptionProof)`

Not present anywhere: `FHE.ne`, `FHE.and`, `FHE.not`, `FHE.xor`, `FHE.div`, `FHE.rem`, `FHE.min`,
`FHE.max`, `FHE.neg`, bit-shifts, `FHE.rand*`, `FHE.requestDecryption`, `FHE.isSenderAllowed`.

## 5. Converting encrypted inputs (`FHE.fromExternal`)

Encrypted inputs arrive as an `external*` handle plus a single `bytes calldata inputProof`. Convert
with `FHE.fromExternal(handle, inputProof)`, then **immediately** `FHE.allowThis(...)` on anything
you persist. Multiple encrypted params in one call **share one `inputProof`** (order maps to the
test's `handles[0]`, `handles[1]`, ...).

```solidity
function placeOrder(
    externalEuint64 encCollateral,
    externalEuint64 encLimitPrice,
    externalEbool   encIsLong,
    bytes calldata  inputProof,
    uint64          leverage
) external {
    euint64 encColl  = FHE.fromExternal(encCollateral, inputProof);
    euint64 encPrice = FHE.fromExternal(encLimitPrice, inputProof);
    ebool   encDir   = FHE.fromExternal(encIsLong, inputProof);
    // ... allowThis on whatever you store
}
```

## 6. ACL / permissions — required after producing a ciphertext

**Any `euint*`/`ebool` you persist, return, pass to another contract, or later decrypt must get the
right ACL call in the same transaction that produces it** — otherwise it reverts with `ACLNotAllowed`
when later used (see §12).

- `FHE.allowThis(x)` — let **this contract** use `x` in a later tx. Call on every ciphertext you
  store in state (and right after `FHE.fromExternal`).
- `FHE.allow(x, addr)` — grant a **specific address** (user or collaborating contract) persistent
  permission to use/decrypt `x`.
- `FHE.allowTransient(x, addr)` — grant permission **only for the current tx**, before handing `x`
  to another contract (a confidential-token transfer) or returning an `ebool` a caller will
  `FHE.select` on.
- `FHE.makePubliclyDecryptable(x)` — mark `x` decryptable by anyone off-chain; prerequisite for the
  async reveal flow.

```solidity
// grant this + a collaborating contract + the user
FHE.allowThis(encSize);
FHE.allow(encSize, address(positionManager));
FHE.allow(encSize, msg.sender);

// transient grant right before a confidential transfer
FHE.allowTransient(actual, address(token));
token.confidentialTransfer(msg.sender, actual);
```

**Access control is plaintext**, not FHE (`FHE.isSenderAllowed` is never used):

```solidity
modifier onlyAuthorised() {
    require(authorised[msg.sender] || msg.sender == owner, "Not authorised");
    _;
}
```

`FHE.isInitialized(x)` is the only FHE-side "is this handle usable" check (init-or-add pattern):

```solidity
if (FHE.isInitialized(_collateral[from])) {
    _collateral[from] = FHE.add(_collateral[from], amount);
} else {
    _collateral[from] = amount;
}
```

## 7. Branch-free encrypted logic (`FHE.select` + comparisons)

**You cannot branch on an encrypted value with a plaintext `if`.** Compute an `ebool`, then choose
with `FHE.select(cond, ifTrue, ifFalse)`.

```solidity
// clamp instead of revert — never reveal a balance by reverting
euint64 actual = FHE.select(FHE.ge(_collateral[msg.sender], requested), requested, _collateral[msg.sender]);

// direction-dependent condition, accumulate with FHE.or
ebool slLong  = FHE.lt(encCurrentPrice, trig.stopLoss);
ebool slShort = FHE.gt(encCurrentPrice, trig.stopLoss);
ebool slFired = FHE.select(pos.isLong, slLong, slShort);
triggered     = FHE.or(triggered, slFired);

// encrypted counting — turn an ebool into 0/1 and add
ebool votedForReporter = FHE.eq(vote, FHE.asEuint8(1));
forReporter = FHE.add(forReporter, FHE.select(votedForReporter, FHE.asEuint8(1), FHE.asEuint8(0)));
```

`FHE.mul` is used only for `encSize = FHE.mul(encCollateral, FHE.asEuint64(leverage))`. Anything
needing division / PnL is done in **plaintext after decryption** inside a fulfill callback, e.g.
`uint64((uint256(decryptedSize) * delta) / pos.entryPrice)`.

## 8. ERC-7984 confidential tokens — summary → [`references/erc7984-tokens.md`](references/erc7984-tokens.md)

Confidential balances move as ERC-7984 tokens (`@openzeppelin/confidential-contracts`). Vaults
**never take a plaintext amount** — they implement `IERC7984Receiver`. The user calls the **token's**
`confidentialTransferAndCall(receiver, encAmount, inputProof, "0x")`; the token verifies the proof
and calls `onConfidentialTransferReceived(operator, from, euint64 amount, data)` on the receiver.
That callback must: `require(msg.sender == address(token))`, credit an `euint64` balance via
init-or-add, grant ACL, and **return `FHE.asEbool(true)` after `FHE.allowTransient(success,
msg.sender)`** (else the token reverts on its `FHE.select`). Payouts do `FHE.allowTransient(amount,
token)` then `token.confidentialTransfer(to, amount)`. Tokens: `ConfidentialWETHWrapper` /
`MockConfidentialUSDT` wrap an ERC-20 (`approve`+`wrap`); `MockConfidentialToken` inherits `ERC7984`
directly (`mint`). ERC-7984 constructor is always `(name, symbol, tokenURI)`.

## 9. Async decryption — summary → [`references/async-decryption.md`](references/async-decryption.md)

No gateway callback. Mark decryptable on-chain, decrypt off-chain, verify on the way back.

- **Form A (reveal only, VulnVault):** `FHE.makePubliclyDecryptable(x)`, unwrap to `bytes32`,
  emit/return the handle; off-chain readers decrypt it. No callback.
- **Form B (request/fulfill, derivatives):** for a reveal that changes state, store the unwrapped
  handles in a `pending*` struct + emit a request event; a permissionless `fulfill*(uint256
  requestId, bytes abiEncodedCleartexts, bytes decryptionProof)` callback runs
  `FHE.checkSignatures(handles, abiEncodedCleartexts, decryptionProof)`, `abi.decode`s the
  cleartexts, `require(req.user != address(0))`, `delete`s the entry, and settles in plaintext.
  Callbacks: `fulfillClose`, `fulfillLiquidation`, `fulfillTrigger`, `fulfillOrder`,
  `fulfillExercise`.

## 10. Structs holding ciphertext

Mix encrypted fields (no default value — guard with `FHE.isInitialized`) with plaintext metadata:

```solidity
struct FuturesPosition {
    euint64 size;           // Encrypted
    euint64 collateralUsed; // Encrypted
    ebool   isLong;         // Encrypted direction: true=long
    uint256 entryPrice;     // Public (8-decimal Chainlink format)
    uint256 openedAt;       // Timestamp
    bool    isOpen;         // Existence flag
}
```

A struct may nest an encrypted mapping (`mapping(address => euint8) encryptedVotes;`). Some structs
also carry `bytes` fields holding an off-chain AES-256-GCM/RSA-OAEP payload — that symmetric layer
is orthogonal to FHEVM but part of the repo's confidentiality model.

## 11. Tests — summary → [`references/testing.md`](references/testing.md)

`import { ethers, fhevm } from "hardhat";` + `import { FhevmType } from "@fhevm/hardhat-plugin";`.
Plain `before()`/`beforeEach()` (no `loadFixture`). Gate every suite: `if (!fhevm.isMock)
this.skip();`. Build inputs with `createEncryptedInput(contractAddr, senderAddr).add64/.add8/.add32/
.addBool → encrypt()` → `{ handles, inputProof }` (fields map positionally to `handles[i]`;
**encrypt against the token address for deposits**). Decrypt with `fhevm.userDecryptEuint(FhevmType.x,
handle, addr, signer)` / `fhevm.publicDecryptEuint(...)` / `fhevm.publicDecryptEbool(...)`. Drive
Form-B callbacks with `fhevm.publicDecrypt([...handles])` → `{ abiEncodedClearValues, decryptionProof
}` fed into the `fulfill*`. In Hardhat **tasks**, call `await fhevm.initializeCLIApi();` first.

## 12. Common gotchas (and the error you'll see)

FHEVM traps the happy-path code doesn't reveal. First four are confirmed against these repos; the
rest are canonical rules from the Zama docs (docs.zama.org/protocol/solidity-guides).

- **Missing ACL → `ACLNotAllowed`, in a *later* tx/function.** The revert surfaces where the handle
  is *used*, not where you forgot the grant — audit the producing function, not the failing one.
- **Receiver callback returns `ebool` without `allowTransient(success, msg.sender)` → the *token*
  reverts** (`ACLNotAllowed`) on its `FHE.select`. Your callback looks fine in isolation.
- **Using an encrypted field before it's set → operates on a zero handle.** Guard first-touch with
  `FHE.isInitialized(x)` and init-or-add; there is no implicit zero for a ciphertext.
- **Encrypting a deposit input against the wrong address.** `createEncryptedInput(addr, sender)`
  binds the proof to **both** `addr` (the **token** for a `confidentialTransferAndCall` deposit, not
  the vault) **and** `sender`. Wrong contract/signer → `FHE.fromExternal` fails. Also: `.add*` order
  must match the `handles[0], handles[1], ...` order the contract reads.
- **Arithmetic has NO overflow protection.** `FHE.add/sub/mul` wrap silently (docs: *"FHE arithmetic
  operators can overflow"*). These repos mostly don't guard it (`FHECounter` notes it omits range
  checks "for simplicity"). In new code, detect and clamp:
  ```solidity
  euint64 tmp = FHE.add(a, b);
  ebool overflowed = FHE.lt(tmp, a);       // wrapped below an input ⇒ overflow
  result = FHE.select(overflowed, a, tmp); // reject on overflow
  ```
- **Transient permission does not survive the transaction.** If `addr` (or this contract) needs `x`
  in a *later* tx, use persistent `allow`/`allowThis`, not `allowTransient`.
- **`div`/`rem` only accept a plaintext divisor.** This workspace sidesteps it by doing division in
  plaintext inside the `fulfill*` callback after decryption.
- **`makePubliclyDecryptable` is required before an off-chain `publicDecrypt`.** A handle only
  `allow`-ed to specific addresses is user-decryptable by them but not publicly decryptable.

## 13. Gas notes (canonical, from the docs)

- **Use a scalar (plaintext) operand when you can** — `FHE.add(x, 42)` ≫ cheaper than `FHE.add(x,
  FHE.asEuint64(42))`. Only wrap a constant in `FHE.asEuint*` when the op needs a ciphertext operand.
- **Pick the smallest encrypted type that fits** — `euint8` for a 0–255 enum, not `euint64`. This
  workspace already does this (`euint8` votes/severity, `euint32` scores, `euint64` money).
- Keep encrypted math minimal; move final arithmetic (PnL, division) to plaintext inside the fulfill
  callback.

## 14. Checklist for new encrypted code

- [ ] Contract `is ZamaEthereumConfig`; types imported from `@fhevm/solidity/lib/FHE.sol`.
- [ ] Every input decrypted with `FHE.fromExternal(handle, inputProof)`, then `FHE.allowThis`.
- [ ] No plaintext `if` on ciphertext — `FHE.select` + `FHE.eq/lt/le/gt/ge`/`FHE.or`; clamp, don't revert.
- [ ] Stay within the §4 API set; do division/PnL math in plaintext inside a fulfill callback.
- [ ] Every persisted/returned/passed ciphertext has its ACL call
      (`allowThis` / `allow` / `allowTransient`); access control is plaintext `require`/modifiers.
- [ ] Encrypted-state reads guarded with `FHE.isInitialized` (init-or-add).
- [ ] Confidential deposits go through `onConfidentialTransferReceived` (require `msg.sender ==
      token`, credit balance, `allowTransient(success, msg.sender)`, return `FHE.asEbool(true)`);
      payouts do `allowTransient(amount, token)` then `confidentialTransfer`. → §8 / reference.
- [ ] Reveals: `makePubliclyDecryptable` + unwrapped `bytes32` handle; state-changing reveals go
      through a `pending*` struct + `fulfill*` callback with `FHE.checkSignatures` +
      `require(req.user != address(0))` + `delete`. → §9 / reference.
- [ ] Tests `if (!fhevm.isMock) this.skip()`, build inputs via
      `createEncryptedInput(...).addXX().encrypt()` (encrypt against the token addr for deposits),
      decrypt with `userDecrypt*` / `publicDecrypt*`. → §11 / reference.
