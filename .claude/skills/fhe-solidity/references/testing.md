# Testing FHE contracts (Hardhat + `@fhevm/hardhat-plugin`)

Full detail for the summary in `SKILL.md` §11.

## Imports and setup

`fhevm` comes from `hardhat`, `FhevmType` from the plugin:

```ts
import { ethers, fhevm } from "hardhat";
import { FhevmType } from "@fhevm/hardhat-plugin";
import { HardhatEthersSigner } from "@nomicfoundation/hardhat-ethers/signers";
// event-arg matching:
import { anyValue } from "@nomicfoundation/hardhat-chai-matchers/withArgs";
```

Setup is plain `before()` (grab signers) + `beforeEach()` (redeploy via typed `__factory`, wire
`collateral.authorise(...)` / `positionManager.authorise(...)`) — **no `loadFixture`**.

**Gate every FHE suite to mock mode** (FHE ops only run on the mock network):

```ts
if (!fhevm.isMock) this.skip();
```

## Building encrypted inputs

`createEncryptedInput(contractAddr, senderAddr)`, add fields **in order**, `encrypt()` →
`{ handles, inputProof }`. Fields map positionally to `handles[i]`, and all share the single
`inputProof`. The `(contractAddr, senderAddr)` pair binds the proof — a wrong address makes
`FHE.fromExternal` fail on-chain (see `SKILL.md` §12).

```ts
const input = fhevm.createEncryptedInput(futuresAddr, user.address);
input.add64(collateralAmount);
input.addBool(isLong);
const { handles, inputProof } = await input.encrypt();
await futures.connect(user).openPosition(handles[0], inputProof, leverage, handles[1]);
```

Builder methods used in this workspace: `.add64(...)`, `.add32(...)`, `.add8(...)`, `.addBool(...)`.
Fluent style also works: `fhevm.createEncryptedInput(addr, signer).add32(value).encrypt()`.

## Funding + depositing confidential tokens

Wrapper token (VulnVault `MockConfidentialUSDT`): mint underlying → approve → `wrap`.
Direct token (derivatives `MockConfidentialToken`): just `mint`. Then deposit by calling the
**token's** overloaded `confidentialTransferAndCall` — **encrypt the input against the token
address, not the receiver**:

```ts
// wrapper funding
await underlyingUSDT.mint(signer.address, 100_000n * DECIMALS_6);   // DECIMALS_6 = 1_000_000n
await underlyingUSDT.connect(signer).approve(cUSDTAddr, 100_000n * DECIMALS_6);
await cUSDT.connect(signer).wrap(signer.address, 100_000n * DECIMALS_6);

// direct funding (derivatives)
await token.connect(user).mint(user.address, amount);

// deposit (both) — encrypt against tokenAddr, call the overload explicitly
const inp = fhevm.createEncryptedInput(tokenAddr, user.address);
inp.add64(amount);
const { handles, inputProof } = await inp.encrypt();
await token.connect(user)
  ["confidentialTransferAndCall(address,bytes32,bytes,bytes)"](receiverAddr, handles[0], inputProof, "0x");
```

Withdraw with an encrypted amount (matches `withdraw(externalEuint64 encAmount, bytes inputProof)`):

```ts
const input = fhevm.createEncryptedInput(collateralAddr, user.address);
input.add64(amount);
const { handles, inputProof } = await input.encrypt();
await collateral.connect(user).withdraw(handles[0], inputProof);
```

## Decrypting results

```ts
// user decryption: (type, handle, contractAddr, signer)
const bal   = await fhevm.userDecryptEuint(FhevmType.euint64, enc, collateralAddr, user);
const score = await fhevm.userDecryptEuint(FhevmType.euint32, handle, reputationAddr, signers[0]);

// public decryption of handles marked makePubliclyDecryptable
const forReporter = await fhevm.publicDecryptEuint(FhevmType.euint8, forReporterHandle);
const reporterWon = await fhevm.publicDecryptEbool(reporterWonHandle);
```

`FhevmType` members used: `FhevmType.euint8`, `FhevmType.euint32`, `FhevmType.euint64`. There is no
`confidentialBalanceOf` in tests — decrypt the handle with `userDecryptEuint`.

## Driving the Form-B request/fulfill callback

`publicDecrypt([...handles])` returns `{ abiEncodedClearValues, decryptionProof, clearValues }`, fed
straight into the on-chain `fulfill*` (SDK `abiEncodedClearValues` maps to contract param
`abiEncodedCleartexts`):

```ts
const pending = await futures.pendingCloses(requestId);
const result = await fhevm.publicDecrypt([
  pending.sizeHandle, pending.collateralHandle, pending.isLongHandle,
]);
await futures.connect(caller).fulfillClose(requestId, result.abiEncodedClearValues, result.decryptionProof);
```

Tests wrap this in helpers like `doFulfillClose` / `doFulfillLiquidation`.

## Hardhat tasks (not tests)

In Hardhat **tasks**, call `await fhevm.initializeCLIApi();` before decrypting (tests don't need it).
The relayer task pattern is in [async-decryption.md](async-decryption.md).

## Note — the non-FHE crypto helper

`VulnVault/test/helpers/encryption.ts` is **not** FHEVM — it's a Node `crypto` AES-256-GCM + RSA-OAEP
dual-encryption module (`generateRSAKeyPair`, `encryptWithAES`, classes `BugReportEncryption` /
`AdminDecryption`) that fills the `bytes encrypted*` struct fields. Orthogonal to FHE; don't confuse
it with the `fhevm` encrypted-input path.
