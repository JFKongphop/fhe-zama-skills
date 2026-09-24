# Build & manifest reference (MV3 + Vite)

Everything needed to build, wire, and package the extension. Extracted verbatim from
`confidential-4337-wallet`.

## 1. Shared Vite config (`vite.config.ts`)

The base build (side-panel app) **and** the exports every other config imports.

```ts
// FHE SDK shim + workspace aliases. NOTE: the `/wagmi` subpath MUST precede the base entry.
export const sharedResolve = {
  alias: {
    "@zama-fhe/react-sdk/wagmi": path.resolve(__dirname, "src/zama/wagmi.ts"),
    "@zama-fhe/react-sdk":       path.resolve(__dirname, "src/zama/shim.tsx"),
    "@zhieldwrap/core":          path.resolve(__dirname, "core/index.ts"),
    "@web":                      path.resolve(__dirname, "web"),
  },
};
export const sharedDefine = { global: "globalThis" }; // several web3 libs expect a Node `global`
export const sharedBuild = {
  minify: "terser",
  terserOptions: { keep_classnames: true, keep_fnames: true }, // ethers/relayer need names
};

// wagmi@2.19+ removed `watchConnection`, still imported by @zama-fhe/react-sdk/wagmi. Inject a no-op.
function wagmiCompatPlugin(): Plugin {
  return {
    name: "wagmi-watch-connection-shim",
    transform(code, id) {
      if (id.includes("wagmi") && id.includes("actions.js") && !id.includes("@wagmi/core")) {
        if (!code.includes("watchConnection"))
          return { code: code + "\nexport const watchConnection = () => () => {};", map: null };
      }
    },
  };
}

export default defineConfig({
  plugins: [react(), wagmiCompatPlugin()],
  resolve: sharedResolve,
  define: sharedDefine,
  optimizeDeps: {
    include: ["ethers", "wagmi", "viem", "abstractionkit"],
    exclude: ["@zama-fhe/react-sdk", "@zama-fhe/sdk"], // aliased/loaded manually — don't prebundle
  },
  build: {
    ...sharedBuild,
    outDir: "build",                    // ONLY this build empties build/ and copies public/
    rollupOptions: {
      input: { main: path.resolve(__dirname, "index.html") },
      output: {
        entryFileNames: "static/js/[name].js",
        chunkFileNames: "static/js/[name]-[hash].js",
        assetFileNames: "static/[ext]/[name]-[hash].[ext]",
      },
    },
  },
});
```

## 2. The three secondary configs

All three: `publicDir:false`, `emptyOutDir:false`, `outDir:"build/static/js"`, and import
`sharedResolve/sharedDefine/sharedBuild`. They differ only in format and entry.

```ts
// vite.config.background.ts — MV3 service worker, ES MODULE (manifest "type":"module")
plugins: [],                            // no React in the SW
build: { ...sharedBuild, outDir:"build/static/js", emptyOutDir:false,
  lib: { formats:["es"], entry: "src/background.ts", name:"background" },
  rollupOptions: { output: { entryFileNames: "background.js" } } }

// vite.config.inpage.ts — MAIN-world provider, IIFE (injected via <script src>)
lib: { formats:["iife"], entry:"src/chrome/inpage.ts", name:"ZhieldWrapInpage" },
rollupOptions: { output: { entryFileNames:"inpage.js", extend:true } }

// vite.config.inject.ts — ISOLATED-world content script, IIFE (classic content script)
lib: { formats:["iife"], entry:"src/chrome/inject.ts", name:"ZhieldWrapInject" },
rollupOptions: { output: { entryFileNames:"inject.js", extend:true } }
```

**Order matters.** `build:app` runs first and clears `build/`; the three IIFE/ES builds append into
`build/static/js/` afterward. Running `build:app` last (or alone) deletes the other three scripts.

## 3. `manifest.json` (in `public/`, copied by `build:app`)

```jsonc
{
  "manifest_version": 3,
  "name": "Confidential 4337 Wallet",
  "content_security_policy": {
    "extension_pages": "script-src 'self' 'wasm-unsafe-eval'; object-src 'self'; worker-src 'self'"
  },
  "action": { "default_title": "ZhieldWrap", "default_icon": { "16": "...", "48": "...", "128": "..." } },
  "background": { "service_worker": "static/js/background.js", "type": "module" },
  "side_panel": { "default_path": "index.html" },
  "permissions": ["activeTab", "storage", "sidePanel", "notifications", "tabs"],
  "host_permissions": ["https://*/*", "http://*/*"],
  "content_scripts": [{
    "matches": ["file://*/*", "http://*/*", "https://*/*"],
    "js": ["static/js/inject.js"],
    "run_at": "document_start",     // must exist before the page reads window.ethereum
    "all_frames": true
  }],
  "web_accessible_resources": [
    { "resources": ["relayer-sdk-js.umd.cjs", "tfhe_bg.wasm", "kms_lib_bg.wasm"], "matches": ["<all_urls>"] },
    { "resources": ["static/js/inpage.js"], "matches": ["file://*/*", "http://*/*", "https://*/*"] }
  ]
}
```

Key points:
- **CSP `'wasm-unsafe-eval'`** lets the TFHE/KMS WASM run; **`worker-src 'self'`** is why the SDK
  must be single-threaded (`initSDK({thread:0})`). No CDN origins are allowed.
- The **relayer UMD + both WASM files must be in `web_accessible_resources`** — `fhevm.ts` fetches
  the UMD via `chrome.runtime.getURL`, and the SDK fetches the WASM from the same origin.
- **`inpage.js` is web-accessible** so the content script can inject it into the page's MAIN world.
- No `default_popup` — the toolbar click opens the **side panel** (the SW calls
  `chrome.sidePanel.setPanelBehavior({ openPanelOnActionClick: true })`).

## 4. `tsconfig.json` paths (mirror the Vite aliases)

```jsonc
"moduleResolution": "bundler",
"types": ["chrome", "vite/client"],
"paths": {
  "@zama-fhe/react-sdk/wagmi": ["./src/zama/wagmi.ts"],
  "@zama-fhe/react-sdk":       ["./src/zama/shim.tsx"],
  "@zhieldwrap/core":          ["./core/index.ts"],
  "@zhieldwrap/core/*":        ["./core/*.ts"],
  "@web/*":                    ["./web/*"]
},
"include": ["src", "web", "core"]
```
`pnpm type-check` = `tsc --noEmit`. Keep the alias/paths pair in sync — a mismatch type-checks green
but builds a broken bundle (or vice-versa).

## 5. Env (`.env`, gitignored — Vite inlines `VITE_*` at build time)

```
VITE_RPC_URL=…               # Sepolia RPC
VITE_BUNDLER_URL=…           # Pimlico bundler (v2/11155111)
VITE_PAYMASTER_URL=…         # Pimlico paymaster (same URL)
VITE_SPONSORSHIP_POLICY_ID=…
VITE_SPENDING_LIMIT_MODULE=0x51eDE1d7cB232e8CCd516737f606bE9c61D2C488
```
`core/aa.ts` reads these with **static** `import.meta.env.VITE_*` access. A dynamic key or `as any`
cast returns empty at runtime and disables every gasless button. (`src/chrome/rpc.ts` and
`wallet/wagmi.config.ts` also hardcode `https://ethereum-sepolia-rpc.publicnode.com` as a fallback.)

## 6. Packaged SDK assets (vendored in this skill)

The three runtime files that make FHE work under the MV3 CSP are vendored in
[`../assets/`](../assets/) so this skill can scaffold a new extension self-contained:

| File | Goes to | Role |
|---|---|---|
| `relayer-sdk-js.umd.cjs` | `public/` | single-threaded UMD relayer SDK (loaded via `chrome.runtime.getURL`) |
| `tfhe_bg.wasm` | `public/` | TFHE WASM (encrypt/decrypt) |
| `kms_lib_bg.wasm` | `public/` | KMS WASM (key management) |

They are pinned to **`@zama-fhe/sdk@2.5.0`** with sha256 checksums in
[`../assets/README.md`](../assets/README.md). **They must match the consuming project's
`@zama-fhe/sdk` version** — a mismatch breaks encryption at runtime with no clear error. To use:
copy all three into the new project's `public/`, list them in `web_accessible_resources` (§3), then
`shasum -a 256` to verify. If you bump the SDK, regenerate from the upgraded `node_modules/
@zama-fhe/sdk` (WASM) + the relayer UMD bundle and update the checksums.

## 7. Load & package

```bash
pnpm install
cp .env.example .env      # fill VITE_*
pnpm build                # → build/  (loadable unpacked)
```
Load unpacked: `chrome://extensions` → Developer mode → **Load unpacked** → select `build/` →
open the side panel from the toolbar.

```bash
pnpm package        # pnpm build + node scripts/package.mjs → dist/zhieldwrap-<version>.zip
pnpm package:cws    # same, then strips `key`/`update_url` from the zipped manifest (CWS rejects them)
```
`scripts/package.mjs` is zero-dependency: it stages a copy of `build/` under `dist/`, optionally
strips CWS-forbidden manifest fields, and shells out to system `zip`. Run `pnpm build` first (it
errors if `build/manifest.json` is missing).
