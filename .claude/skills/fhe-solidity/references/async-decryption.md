# Async decryption flow

This workspace does **not** use a gateway `FHE.requestDecryption` / `onlyGateway` callback.
Decryption is a two-step public-decryption pattern: mark decryptable on-chain, decrypt off-chain,
then (for state changes) verify on the way back with `FHE.checkSignatures`. Full detail for the
summary in `SKILL.md` §9. Two forms are used.

## Form A — reveal only (VulnVault)

Mark decryptable, unwrap to `bytes32`, emit/return the handle. Off-chain readers decrypt it (tests
use `fhevm.publicDecrypt*`). No callback.

```solidity
FHE.makePubliclyDecryptable(forReporter);
FHE.makePubliclyDecryptable(reporterWonEnc);
_reporterWonHandle[disputeId] = ebool.unwrap(reporterWonEnc);
emit DisputeResolved(disputeId, euint8.unwrap(forReporter), ebool.unwrap(reporterWonEnc));
```

Functions may also `return ebool.unwrap(x);` directly (e.g. `WhitehatReputation`). Events carry raw
handles in one of two styles:

- **`bytes32` handle** (VulnVault) — `event ReportApproved(bytes32 indexed submissionId, bytes32
  bountyHandle);`, emitted as `emit ReportApproved(submissionId, euint64.unwrap(r.encryptedBountyAmount));`.
- **the encrypted type itself** (derivatives) — `event Deposit(address indexed user, euint64
  amount);`. Only ACL-permitted addresses can actually decrypt the emitted handle; the comment notes
  "Handle emitted so the permitted user can decrypt their own history."

VulnVault also stores handles in mappings for later off-chain decryption
(`_forReporterHandle[disputeId] = euint8.unwrap(forReporter);`).

## Form B — request / fulfill with signature verification (derivatives)

For a reveal that drives an on-chain state change (close / liquidate / exercise / fill), store the
handles in a pending-request struct + emit a request event; a permissionless `fulfill*` callback
verifies the cleartexts with `FHE.checkSignatures` before acting.

### Request struct + function

```solidity
struct CloseRequest {
    address user;
    uint256 positionId;
    uint256 currentPrice;
    bytes32 sizeHandle;
    bytes32 collateralHandle;
    bytes32 isLongHandle;
}
mapping(uint256 => CloseRequest) public pendingCloses;

function closePosition(uint256 positionId, uint256 currentPrice) external returns (uint256 requestId) {
    // ... load pos ...
    FHE.makePubliclyDecryptable(pos.size);
    FHE.makePubliclyDecryptable(pos.collateralUsed);
    FHE.makePubliclyDecryptable(pos.isLong);

    requestId = _nextRequestId++;
    pendingCloses[requestId] = CloseRequest({
        user: msg.sender,
        positionId: positionId,
        currentPrice: currentPrice,
        sizeHandle: euint64.unwrap(pos.size),
        collateralHandle: euint64.unwrap(pos.collateralUsed),
        isLongHandle: ebool.unwrap(pos.isLong)
    });
    emit PositionCloseRequested(msg.sender, positionId, requestId);
}
```

### Fulfill callback

Signature is always `(uint256 requestId, bytes calldata abiEncodedCleartexts, bytes calldata
decryptionProof)`. Guard with `require(req.user != address(0), "Unknown request")`, verify, decode,
`delete`, settle:

```solidity
function fulfillClose(
    uint256 requestId,
    bytes calldata abiEncodedCleartexts,
    bytes calldata decryptionProof
) external {
    CloseRequest memory req = pendingCloses[requestId];
    require(req.user != address(0), "Unknown request");

    bytes32[] memory handles = new bytes32[](3);
    handles[0] = req.sizeHandle;
    handles[1] = req.collateralHandle;
    handles[2] = req.isLongHandle;

    FHE.checkSignatures(handles, abiEncodedCleartexts, decryptionProof);
    (uint64 decryptedSize, uint64 decryptedCollateral, bool decryptedIsLong) =
        abi.decode(abiEncodedCleartexts, (uint64, uint64, bool));

    delete pendingCloses[requestId];
    // ... plaintext settlement math (PnL/division happens here, not on ciphertext) ...
    emit PositionClosed(req.user, req.positionId, req.currentPrice);
}
```

`FHE.checkSignatures` argument order is always `(bytes32[] handles, bytes abiEncodedCleartexts,
bytes decryptionProof)`.

### All request/fulfill pairs in the derivatives repo

| Contract | Request struct | Request fn | Fulfill callback | Decoded cleartext tuple |
| --- | --- | --- | --- | --- |
| PerpetualFutures | `CloseRequest` | `closePosition` | `fulfillClose` | `(uint64, uint64, bool)` |
| PerpetualFutures | `LiquidationRequest` | (liquidation req) | `fulfillLiquidation` | — |
| PerpetualFutures | `TriggerRequest` | (trigger req) | `fulfillTrigger` | `(bool, uint64, uint64, bool)` |
| LimitOrderBook | `FillRequest` | (fill req) | `fulfillOrder` | — |
| OptionsPool | `ExerciseRequest` | (exercise req) | `fulfillExercise` | 4 handles (itm/size/strike/isCall) |

Each request struct stores the participant address(es) + a `currentPrice` snapshot + the unwrapped
`bytes32` handles.

## Off-chain fulfiller (`tasks/relayer.ts`)

The production counterpart to the KMS oracle:

```ts
const pending = await futures.pendingCloses(requestId);
const result = await fhevm.publicDecrypt(handles);   // { abiEncodedClearValues, decryptionProof, clearValues }
await futures.fulfillClose(requestId, result.abiEncodedClearValues, result.decryptionProof, { gasLimit: 5_000_000n });
```

`task:fulfill-all-closes` scans `PositionCloseRequested` events via `queryFilter` and fulfills each.
Note the SDK field `result.abiEncodedClearValues` maps to the contract param `abiEncodedCleartexts`.
