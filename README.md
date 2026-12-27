# Resolving ESLint types from @next/eslint-plugin-next

Tested with Node.js 26.13.1 and pnpm 12.23.0.

```sh
git clone --single-branch --branch repro-eslint-peer https://github.com/thernstig/next.js.git next-eslint-peer-repro
cd next-eslint-peer-repro
pnpm install --frozen-lockfile --ignore-scripts
pnpm build
```

Compilation succeeds but type checking fails:

```text
…/node_modules/@next/eslint-plugin-next/dist/index.d.ts(1,35): error TS2307: Cannot find module 'eslint' or its corresponding type declarations.
```

Run `pnpm typecheck` to reproduce the same error with just TypeScript and [index.ts](./index.ts). The build uses `skipLibCheck: false` so TypeScript checks the plugin declarations.

## Controls

Try either change separately in [pnpm-workspace.yaml](./pnpm-workspace.yaml), then run `pnpm install --ignore-scripts` and `pnpm build` again. Both pass.

1. Change `virtualStoreType: global` to `virtualStoreType: project`.
2. Keep the global store and add:

   ```yaml
   packageExtensions:
     "@next/eslint-plugin-next":
       peerDependencies:
         eslint: "*"
   ```

The example pins Next.js and the plugin to 16.5.3. The same failure and peer dependency workaround were verified with both packages at 16.6.0-canary.37.
