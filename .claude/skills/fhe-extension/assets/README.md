# Packaged Zama SDK assets (vendored)

The three runtime files an MV3 extension needs to run the Zama FHE stack under the CSP. They are
**bundled here so this skill can scaffold a new extension self-contained** — the upstream
`@zama-fhe/react-sdk` worker+CDN path is CSP-blocked, so a new project must ship these packaged
assets and load them via `chrome.runtime.getURL` (see `../references/build-and-manifest.md`).

## Files

| File | Size | Role |
|---|---|---|
| `relayer-sdk-js.umd.cjs` | 783 KB | Zama Relayer SDK, **single-threaded UMD** build (loaded via a `<script>` tag → `window.relayerSDK`) |
| `tfhe_bg.wasm` | 4.7 MB | TFHE WASM — FHE encrypt/decrypt |
| `kms_lib_bg.wasm` | 649 KB | KMS WASM — key management |

## Pinned version — `@zama-fhe/sdk@2.5.0`

These were copied from `confidential-4337-wallet/public/` where `package.json` pins
`@zama-fhe/sdk: 2.5.0`. **They MUST match the `@zama-fhe/sdk` version of the project that consumes
them** — a mismatch breaks encryption at runtime with no clear error.

sha256 (verify after copying into a project's `public/`):

```
37d209dfa9bee3b10181c1cc78e7c7585d966b6a13c43f5371f6d5695b5fa1a3  relayer-sdk-js.umd.cjs
0327cfc48dd89111e600115a3c28455016706717399c789273a2ef240d2fe2d6  tfhe_bg.wasm
c1265d30e56654118c76f648fc8c92b8bcc0c2a80f0c207512335f9629cf4a29  kms_lib_bg.wasm
```

```bash
# from a project's public/ dir:
shasum -a 256 relayer-sdk-js.umd.cjs tfhe_bg.wasm kms_lib_bg.wasm
```

## Using them in a new extension

1. Copy all three into the new project's `public/` (run from the workspace root; set `DEST`):

   ```bash
   DEST=path/to/new-extension/public && cp .claude/skills/fhe-extension/assets/{relayer-sdk-js.umd.cjs,tfhe_bg.wasm,kms_lib_bg.wasm} "$DEST"/
   ```
2. List them in `manifest.json` → `web_accessible_resources` (see the build reference).
3. Load the UMD via `chrome.runtime.getURL("relayer-sdk-js.umd.cjs")`; the SDK fetches the two
   `.wasm` files from the same origin. Call `initSDK({ thread: 0 })`.

## Keeping them fresh (when bumping `@zama-fhe/sdk`)

These are a **frozen snapshot** — regenerate them if you upgrade the SDK. The WASM ships inside the
`@zama-fhe/sdk` npm package; the UMD is the relayer SDK's single-threaded browser bundle. After a
version bump, re-copy from the upgraded project's `public/` (or from `node_modules/@zama-fhe/sdk`),
update the version + checksums above, and re-verify the extension can decrypt.
