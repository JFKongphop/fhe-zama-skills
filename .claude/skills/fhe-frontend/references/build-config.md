# Build & config for the Zama react-sdk frontend

Full detail for `SKILL.md` §7. The SDK does not run in the browser without the COOP/COEP headers,
and the app will not build without the wagmi compatibility shims. Both frontends share the same
shape; VulnVault (react-sdk 2.5.0) needs one extra shim + node fallbacks that derivatives (^3.0.0)
does not.

## `next.config.js`

Both set COOP/COEP headers on every route and a `NormalModuleReplacementPlugin` that rewrites
`wagmi/actions` **only when the import originates inside `@zama-fhe`** (avoids aliasing your own
app's imports).

### Shared essentials

```js
async headers() {
  return [{
    source: '/(.*)',
    headers: [
      { key: 'Cross-Origin-Opener-Policy',  value: 'same-origin' },
      { key: 'Cross-Origin-Embedder-Policy', value: 'require-corp' },
    ],
  }];
},
```

- These enable `crossOriginIsolated` / SharedArrayBuffer, which the relayer SDK's WASM needs. There
  is **no** `experiments.asyncWebAssembly` flag in either config — the SDK bundles its own WASM
  handling; the headers are what's required.

### derivatives (`^3.0.0`) — minimal webpack

```js
const path = require('path');
const webpack = require('webpack');

webpack(config) {
  config.plugins.push(
    new webpack.NormalModuleReplacementPlugin(/^wagmi\/actions$/, (resource) => {
      if (resource.context && resource.context.includes('@zama-fhe')) {
        resource.request = path.resolve(__dirname, 'lib/wagmi-actions-shim.ts');
      }
    }),
  );
  return config;
},
```

### VulnVault (`2.5.0`) — extra shim + node fallbacks

VulnVault additionally (a) sets node-polyfill fallbacks to `false`, (b) pushes `externals`, and
(c) shims **`wagmi` itself** (not just `wagmi/actions`), because 2.5.0 references more old wagmi
names:

```js
webpack: (config) => {
  config.resolve.fallback = {
    ...config.resolve.fallback,
    fs: false, net: false, tls: false, os: false, path: false,
    https: false, http: false, stream: false, crypto: false,
    '@react-native-async-storage/async-storage': false,
  };
  config.externals.push('pino-pretty', 'encoding');

  config.plugins.push(
    new webpack.NormalModuleReplacementPlugin(/^wagmi\/actions$/, (r) => {
      if (r.context && r.context.includes('@zama-fhe'))
        r.request = path.resolve(__dirname, 'lib/wagmi-actions-shim.ts');
    }),
  );
  config.plugins.push(
    new webpack.NormalModuleReplacementPlugin(/^wagmi$/, (r) => {
      if (r.context && r.context.includes('@zama-fhe'))
        r.request = path.resolve(__dirname, 'lib/wagmi-shim.ts');
    }),
  );
  return config;
},
```

## Shim files

The Zama SDK builds were compiled against a pre-2.14 wagmi that exported names wagmi ≥2.14 renamed
or removed. The shims re-export everything and alias the old names.

`lib/wagmi-actions-shim.ts` — derivatives (`watchConnections` → `watchConnection`):

```ts
export * from 'wagmi/actions';
export { watchConnections as watchConnection } from 'wagmi/actions';
```

VulnVault's `lib/wagmi-actions-shim.ts` aliases two more (`getAccount` → `getConnection`):

```ts
export * from 'wagmi/actions';
export { watchConnections as watchConnection } from 'wagmi/actions';
export { getAccount as getConnection } from 'wagmi/actions';
```

VulnVault's `lib/wagmi-shim.ts` (`useAccount` → `useConnection`):

```ts
export * from 'wagmi';
export { useAccount as useConnection } from 'wagmi';
```

## `lib/wagmi.ts`

Plain wagmi config, `injected()` connector, transport from `NEXT_PUBLIC_RPC_URL`. No Zama config
here — the relayer/gateway lives in the SDK's `SepoliaConfig` (see `app/providers.tsx`).

derivatives — sepolia only:

```ts
import { createConfig, http } from 'wagmi';
import { sepolia } from 'wagmi/chains';
import { injected } from 'wagmi/connectors';

export const wagmiConfig = createConfig({
  chains: [sepolia],
  connectors: [injected()],
  transports: { [sepolia.id]: http(process.env.NEXT_PUBLIC_RPC_URL) },
});
```

VulnVault — adds `hardhat` for local dev (FHE ops still target sepolia, keyed in `providers.tsx`):

```ts
import { hardhat, sepolia } from 'wagmi/chains';

export const wagmiConfig = createConfig({
  chains: [hardhat, sepolia],
  connectors: [injected()],
  transports: {
    [hardhat.id]: http(process.env.NEXT_PUBLIC_RPC_URL || 'http://127.0.0.1:8545'),
    [sepolia.id]: http(process.env.NEXT_PUBLIC_RPC_URL || undefined),
  },
});
```

## Environment variables

**No relayer/gateway/ACL/KMS env var exists** — those come from the SDK's `SepoliaConfig`. Only the
RPC URL and contract addresses are env-driven. Contract addresses default to a zero address when
unset (`lib/contracts.ts`), and hooks guard against that.

derivatives `.env.local.example`:

```
NEXT_PUBLIC_RPC_URL=
NEXT_PUBLIC_TOKEN_ADDRESS=
NEXT_PUBLIC_COLLATERAL_ADDRESS=
NEXT_PUBLIC_ORACLE_ADDRESS=
NEXT_PUBLIC_FUTURES_ADDRESS=
NEXT_PUBLIC_OPTIONS_ADDRESS=
NEXT_PUBLIC_POSITION_MANAGER_ADDRESS=
NEXT_PUBLIC_UNDERLYING_ADDRESS=   # optional ERC-20 underlying for the wrapper
```

(`NEXT_PUBLIC_LIMIT_ORDER_BOOK_ADDRESS` is read in code but missing from the example file.)

VulnVault `.env.local.example` adds `NEXT_PUBLIC_CHAIN_ID=31337` (local hardhat) and
`NEXT_PUBLIC_ADMIN_RSA_KEY` (hex RSA public key for the AES/RSA report layer — **not** FHE). Its FHE
ops target sepolia regardless.
