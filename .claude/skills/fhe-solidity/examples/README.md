# Examples

Runnable reference for the conventions in `../SKILL.md`. A minimal confidential vault plus its
Hardhat test, exercising the core patterns in one place:

| Convention | Where in the example |
| --- | --- |
| `is ZamaEthereumConfig`, imports from `@fhevm/solidity/lib/FHE.sol` | `ConfidentialVault.sol` top |
| `FHE.fromExternal(handle, inputProof)` | `deposit`, `withdraw` |
| `FHE.isInitialized` init-or-add | `deposit` |
| ACL: `allowThis` + `allow` | `deposit`, `withdraw` |
| Branch-free clamp: `FHE.select` + `FHE.ge`, no revert | `withdraw` |
| Encrypted `euint64` balance + `myBalance()` handle read | state + `myBalance` |
| Form-B reveal: `makePubliclyDecryptable` + `unwrap` + `pending*` struct | `requestBalanceReveal` |
| `FHE.checkSignatures(handles, abiEncodedCleartexts, decryptionProof)` + `abi.decode` + `delete` | `fulfillBalanceReveal` |
| Test: `if (!fhevm.isMock) this.skip()` | test `beforeEach` |
| Test: `createEncryptedInput(vaultAddr, sender).add64().encrypt()` | `encAmount` helper |
| Test: `userDecryptEuint(FhevmType.euint64, …)` | `readBalance` helper |
| Test: `publicDecrypt([...])` → `fulfill*` | last test |

The ERC-7984 confidential-token deposit path is **intentionally omitted** here so the contract
compiles with no external token dependency — see [`../references/erc7984-tokens.md`](../references/erc7984-tokens.md)
for the `onConfidentialTransferReceived` receiver version.

## How to run

These files live inside the skill and are **not** wired into a compiling project here — the import
resolution errors you see in an editor are just because `@fhevm/*` isn't installed in this folder.
To actually build and test, drop them into either repo (both already have the deps + Hardhat +
`@fhevm/hardhat-plugin` configured):

```bash
# from VulnVault/ or confidential-derivatives-zama/
cp path/to/skills/fhe-solidity/examples/ConfidentialVault.sol      contracts/
cp path/to/skills/fhe-solidity/examples/ConfidentialVault.test.ts  test/

npx hardhat test test/ConfidentialVault.test.ts   # runs on the mock FHEVM network
```

## Verification status

✅ **Verified passing.** These files were compiled and run against `confidential-derivatives-zama`'s
real toolchain (`@fhevm/solidity ^0.11.1`, `@fhevm/hardhat-plugin ^0.4.2`, solc 0.8.30, cancun):
the contract compiled cleanly and all 5 tests passed —

```
ConfidentialVault
  ✔ credits an encrypted deposit
  ✔ accumulates multiple deposits (init-or-add)
  ✔ withdraws up to the balance
  ✔ clamps an over-withdrawal instead of reverting
  ✔ reveals a balance via the Form-B request/fulfill flow
  5 passing
```

If you upgrade the pinned FHEVM versions and an API surface shifts, the target repo's own
contracts/tests remain the source of truth — reconcile against them.
