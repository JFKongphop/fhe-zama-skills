# FHE dev playbook

How to use the two Claude Code skills in this workspace to build, test, and ship confidential
(Zama FHEVM) features across the `VulnVault` and `confidential-derivatives-zama` repos.

## The two skills

| Skill | Covers | Invoke |
| --- | --- | --- |
| **`fhe-solidity`** | Confidential Solidity: encrypted types, ACL, branch-free logic, ERC-7984 tokens, async decryption, Hardhat tests | `/fhe-solidity` or just start editing `contracts/**.sol` / `test/**` |
| **`fhe-frontend`** | Next.js + wagmi + `@zama-fhe/react-sdk`: provider, `useEncrypt`, `useUserDecrypt`, `usePublicDecrypt`, wagmi writes, `next.config.js` | `/fhe-frontend` or start editing `frontend/**` |

Both **auto-trigger** on the matching file types and keywords — you usually don't need to invoke
them by name. Each has a lean `SKILL.md` plus `references/` loaded on demand, and `fhe-solidity` has
a verified `examples/` contract+test.

Location: `.claude/skills/` (this workspace only). To use them in other projects, copy the two skill
folders into `~/.claude/skills/`.

## Task → skill map

| I want to… | Skill(s) | Start at |
| --- | --- | --- |
| Add/edit a confidential contract | `fhe-solidity` | `SKILL.md` §2–§7 |
| Take an encrypted amount as input | `fhe-solidity` | §5 `FHE.fromExternal` |
| Branch on an encrypted value | `fhe-solidity` | §7 `FHE.select` |
| Accept confidential-token deposits | `fhe-solidity` | §8 + `references/erc7984-tokens.md` |
| Reveal an encrypted value | `fhe-solidity` | §9 + `references/async-decryption.md` |
| Write/adjust Hardhat FHE tests | `fhe-solidity` | §11 + `references/testing.md` |
| Debug an `ACLNotAllowed` / proof error | `fhe-solidity` | §12 gotchas |
| Wire the Zama provider in the app | `fhe-frontend` | §2 |
| Encrypt a form input in the UI | `fhe-frontend` | §3 + `references/hooks-cookbook.md` |
| Show a decrypted value to a user | `fhe-frontend` | §4 |
| Drive a public reveal from the UI | `fhe-frontend` | §5 |
| Send a confidential tx (deposit/open) | `fhe-frontend` | §6 |
| Fix a build/WASM/wagmi-shim issue | `fhe-frontend` | §7 + `references/build-config.md` |

## Golden rule: the two sides must agree

A confidential feature is one contract convention + its mirror on the frontend. Keep these four
pairs in sync — most bugs are a mismatch here:

| Concern | Contract (`fhe-solidity`) | Frontend (`fhe-frontend`) |
| --- | --- | --- |
| Encrypted input | `externalEuint64 x, bytes inputProof` + `FHE.fromExternal` | `useEncrypt().mutateAsync({values:[{value,type:'euint64'}], contractAddress, userAddress})` |
| Proof binding | proof verified by the contract the user calls | `contractAddress` = that same contract (the **token** for deposits) |
| Param order | `fromExternal` calls / function arg order | `values[]` order → `handles[0..n]` order |
| Reveal | `makePubliclyDecryptable` + `fulfill*` + `checkSignatures` | `usePublicDecrypt().mutateAsync(handles)` → `fulfill*` args |
| Read access | `FHE.allow(handle, user)` / `allowThis` | `useAllow` + `useUserDecrypt({handles:[{handle,contractAddress}]})` |

## Workflow A — new confidential contract, end to end

1. **Design the state.** Decide which fields are encrypted (`euint64` default) vs plaintext. →
   `fhe-solidity` §3, §10.
2. **Write the contract.** `is ZamaEthereumConfig`; convert inputs with `FHE.fromExternal` + immediate
   `FHE.allowThis`; branch with `FHE.select` (clamp, never revert); add the ACL call after every
   ciphertext you persist/return/pass. → §2, §5, §6, §7. Model it on `examples/ConfidentialVault.sol`.
3. **Add reveal if needed.** Simple emit-handle (Form A) or request/fulfill + `checkSignatures`
   (Form B). → §9 / `references/async-decryption.md`.
4. **Write the test.** `if (!fhevm.isMock) this.skip()`, `createEncryptedInput(...).addXX().encrypt()`,
   `userDecryptEuint` / `publicDecrypt`. Model it on `examples/ConfidentialVault.test.ts`. →
   `references/testing.md`.
5. **Run it.**
   ```bash
   cd confidential-derivatives-zama   # or VulnVault
   npm ci                             # first time only
   npx hardhat test test/YourThing.test.ts
   ```
6. **Walk the §14 checklist** before you call it done.

## Workflow B — expose that feature in the UI

1. **Provider is already set** (`app/providers.tsx`) — reuse it. If starting a new app, copy the §2
   `<ZamaProvider>` wiring and the §7 `next.config.js` + shims first, or the build breaks. →
   `fhe-frontend` §2, §7 / `references/build-config.md`.
2. **Encrypt the input** in a hook with `useEncrypt` — remember `bytesToHex(handles[i])` +
   `bytesToHex(inputProof)`, and `contractAddress` = the contract the user calls. → §3.
3. **Send the tx** with `useWriteContract().writeContractAsync`, `gas: 15_000_000n` for FHE writes;
   deposits call the token's `confidentialTransferAndCall(vault, encAmount, inputProof, '0x')`. → §6.
4. **Show results** with `useAllow` + `useIsAllowed` + `useUserDecrypt` (read `data?.[handle]`); or
   `usePublicDecrypt` → `fulfill*` for a public reveal. → §4, §5 / `references/hooks-cookbook.md`.
5. **Verify the build.**
   ```bash
   cd confidential-derivatives-zama/frontend
   npm ci            # first time only
   npx next build
   ```
6. **Walk the §9 checklist.**

## Workflow C — debug a confidential bug

Start at **`fhe-solidity` §12** (gotchas). The frequent ones:

- **`ACLNotAllowed` in a later tx** → a ciphertext used/returned/passed is missing its
  `allowThis`/`allow`/`allowTransient`. Audit the function that *produced* the handle, not the one
  that reverted.
- **Receiver callback reverts on the token side** → return `FHE.asEbool(true)` **after**
  `FHE.allowTransient(success, msg.sender)`.
- **Proof failure in `FHE.fromExternal`** → frontend encrypted against the wrong `contractAddress`
  (must be the contract the user calls — the **token** for deposits) or wrong `values[]` order.
- **Silent zero** → used an encrypted field before `FHE.isInitialized`.
- **Frontend passes garbage bytes** → forgot `bytesToHex` on `handles[i]`/`inputProof`.
- **App won't build** → missing COOP/COEP headers or the `@zama-fhe`-scoped `wagmi/actions` shim
  (`fhe-frontend` §7).

## Verification commands (how these skills were validated)

```bash
# Solidity: example compiles + tests pass
cd confidential-derivatives-zama && npm ci
cp .claude/.../examples/ConfidentialVault.sol contracts/ && cp .../ConfidentialVault.test.ts test/
npx hardhat test test/ConfidentialVault.test.ts    # → 5 passing

# Frontend: production build compiles + typechecks
cd confidential-derivatives-zama/frontend && npm ci
npx next build                                     # → Compiled successfully
```

`npm ci` installs into gitignored `node_modules`; `npx hardhat test` / `npx next build` produce
gitignored `artifacts`/`cache`/`.next`. Clean up with `rm -rf node_modules artifacts cache types
.next` per directory if you want the repos pristine.

## Ground truth

The skills are extracted verbatim from these repos and (for Solidity) cross-checked against
docs.zama.org/protocol/solidity-guides. If any skill guidance ever conflicts with the repo's own
working code, **the repo is the source of truth** — the code compiled and ran; update the skill to
match.
