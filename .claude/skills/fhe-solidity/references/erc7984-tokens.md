# ERC-7984 confidential token integration

Confidential balances move as ERC-7984 tokens from `@openzeppelin/confidential-contracts`
(note: package is `@openzeppelin/confidential-contracts`, **not** `contracts-confidential`).
Vaults receive deposits by implementing the **receiver callback**; they never take a plaintext
amount. Full detail for the summary in `SKILL.md` §8.

## Imports

```solidity
import {IERC7984} from "@openzeppelin/confidential-contracts/interfaces/IERC7984.sol";
import {IERC7984Receiver} from "@openzeppelin/confidential-contracts/interfaces/IERC7984Receiver.sol";
// wrappers / tokens:
import {ERC7984ERC20Wrapper} from "@openzeppelin/confidential-contracts/token/ERC7984/extensions/ERC7984ERC20Wrapper.sol";
import {ERC7984} from "@openzeppelin/confidential-contracts/token/ERC7984/ERC7984.sol";
```

## Receiving deposits — `onConfidentialTransferReceived`

A receiver contract is `is ZamaEthereumConfig, IERC7984Receiver`. The user calls the **token's**
`confidentialTransferAndCall(receiver, encAmount, inputProof, "0x")` directly; the token verifies
the proof and invokes the callback with an already-decoded `euint64 amount`. **No `setOperator` is
needed** — the design comment (`Collateral.sol`) states: "No setOperator needed — user calls TOKEN
directly; TOKEN calls onConfidentialTransferReceived."

The callback must:
1. require `msg.sender == address(token)`;
2. credit an `euint64` balance via init-or-add (`FHE.isInitialized`);
3. grant ACL (`allowThis`, `allow(..., from)`);
4. return `ebool success = FHE.asEbool(true)` **after** `FHE.allowTransient(success, msg.sender)`
   so the token can `FHE.select` on it — otherwise the token reverts with `ACLNotAllowed`.

```solidity
function onConfidentialTransferReceived(
    address /* operator */,
    address from,
    euint64 amount,
    bytes calldata /* data */
) external override returns (ebool) {
    require(msg.sender == address(token), "Collateral: only token");

    if (FHE.isInitialized(_collateral[from])) {
        _collateral[from] = FHE.add(_collateral[from], amount);
    } else {
        _collateral[from] = amount;
    }

    FHE.allowThis(_collateral[from]);
    FHE.allow(_collateral[from], from);
    FHE.allow(amount, from);

    emit Deposit(from, amount);

    // TOKEN needs transient ACL access to the returned ebool so it can FHE.select(success, ...)
    // to decide whether to refund. Without this, TOKEN gets ACLNotAllowed on its FHE.select call.
    ebool success = FHE.asEbool(true);
    FHE.allowTransient(success, msg.sender); // msg.sender = TOKEN
    return success;
}
```

VulnVault's `BountyVault.onConfidentialTransferReceived` is the same shape with an extra
`require(from == programAdmin, "Only admin")`, initializes all four `VaultState` balances on first
deposit, and deliberately reverts its plaintext `deposit(...)` with
`"Use token.confidentialTransferAndCall"` (the `deposit` selector still exists in `IBountyVault`).

## Sending confidential funds out — `confidentialTransfer`

Grant the token transient access to the amount, then call `confidentialTransfer(to, amount)`:

```solidity
FHE.allowTransient(actual, address(token));
token.confidentialTransfer(msg.sender, actual);
```

Seen at `BountyVault.releaseBounty`/`executeWithdrawal` (`cUSDT.confidentialTransfer(recipient,
actual)` / `cUSDT.confidentialTransfer(msg.sender, amount)`) and `Collateral.withdraw`
(`token.confidentialTransfer(msg.sender, actual)`), each preceded by an `allowTransient` to the
token. Payouts clamp the amount first with `FHE.select(FHE.ge(balance, requested), requested,
balance)`.

## Wrappers and mocks

The ERC-7984 constructor is always 3-arg: `(name, symbol, tokenURI)`.

- **`ConfidentialWETHWrapper is ZamaEthereumConfig, ERC7984ERC20Wrapper`** — wraps an ERC-20 1:1.
  Chains both base constructors:
  ```solidity
  constructor(IERC20 underlying)
      ERC7984("Confidential WETH", "cWETH", "")
      ERC7984ERC20Wrapper(underlying) {}
  ```
  No custom `wrap`/`unwrap` — both inherited from `ERC7984ERC20Wrapper`:
  - `wrap(address to, uint256 amount) -> bytes32`
  - `unwrap(address from, address to, bytes32 encryptedAmount, bytes inputProof) -> bytes32`

  Usage: (1) `weth.approve(wrapper, amount)`, (2) `wrapper.wrap(user, amount)`, (3) to exit
  `wrapper.unwrap(user, user, encAmount, inputProof)`. Underlying is 18-decimal.

- **`MockConfidentialUSDT is ZamaEthereumConfig, ERC7984ERC20Wrapper`** (VulnVault) — same wrapper
  pattern, `ERC7984("Confidential USDT", "cUSDT", "")`, 6-decimal underlying `MockERC20`, plus a
  test-only mint that bypasses the underlying:
  ```solidity
  function mint(address to, uint64 amount) external { _mint(to, FHE.asEuint64(amount)); }
  ```
  Funding a signer requires `underlying.mint` → `approve` → `cUSDT.wrap`.

- **`MockConfidentialToken is ZamaEthereumConfig, ERC7984`** (derivatives) — inherits `ERC7984`
  **directly** (no underlying, no wrap/unwrap), `ERC7984("Mock Confidential WETH", "cWETH", "")`,
  same `mint(address,uint64) -> _mint(to, FHE.asEuint64(amount))`. Funding is a direct
  `token.mint(user, amount)`.

## Deposit flow end-to-end

The user/admin calls the **token's** `confidentialTransferAndCall(receiver, encAmount, inputProof,
"0x")` (the encrypted input is created against the **token** address, not the receiver — see the
gotcha in `SKILL.md` §12). The token verifies the proof, then calls
`onConfidentialTransferReceived(operator, from, amount, data)` on the receiver with an
already-decoded `euint64 amount`. The receiver checks `msg.sender == address(token)`, credits the
encrypted balance (`FHE.add` or direct assign on first deposit), grants ACL, emits a `Deposit`
event, and returns `FHE.asEbool(true)`.

Frontend ABI form (`frontend/lib/contracts.ts`): `confidentialTransferAndCall(address to, bytes32
encAmount, bytes inputProof, bytes data)` with empty outputs; `confidentialBalanceOf(address) ->
bytes32` (encrypted-balance handle) exists in the frontend ABI but **not** in the tests, which
decrypt handles via `userDecryptEuint` instead.
