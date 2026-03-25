# Tech Context

## Workspace Model

- Package manager: `yarn@1.22.22`
- Monorepo: Yarn workspaces
- Workspaces:
  - `excalidraw-app`
  - `packages/*`
  - `examples/*`

## Runtime Stack

- Language: TypeScript
- UI: React 19.0.0
- DOM renderer: React DOM 19.0.0
- Build tool: Vite 5.0.12
- App bundling: Vite with `@vitejs/plugin-react`
- Package bundling: custom build scripts using esbuild-oriented package build flow
- Testing: Vitest 3.0.6 with `jsdom`
- Type checking: TypeScript 5.9.3
- State management:
  - React component state in the editor runtime
  - Jotai 2.11.0 for app-local UI state
- Collaboration and backend-related client deps:
  - `socket.io-client` 4.7.2
  - `firebase` 11.3.1
- Rendering and editor-specific deps:
  - `roughjs` 4.6.4
  - `@codemirror/*` for code/editor-related capabilities

## Version Constraints

- Node.js: `>=18.0.0`
- Library peer deps:
  - `react`: `^17.0.2 || ^18.2.0 || ^19.0.0`
  - `react-dom`: `^17.0.2 || ^18.2.0 || ^19.0.0`

## Important Build And Dev Commands

- Root app dev server: `yarn start`
- Root production-style build: `yarn build`
- Build internal packages: `yarn build:packages`
- Run browser example after package build: `yarn start:example`
- Type check: `yarn test:typecheck`
- Run tests: `yarn test` or `yarn test:app`
- Run full validation: `yarn test:all`
- Update snapshots: `yarn test:update`
- Lint: `yarn test:code`
- Format check: `yarn test:other`
- Auto-fix formatting and lint issues: `yarn fix`

## Tooling Configuration Notes

- `vitest.config.mts` maps internal package imports to source directories via aliases.
- `excalidraw-app/vite.config.mts` uses source aliases for all internal packages during app development.
- The app Vite config enables:
  - TypeScript and ESLint checking in overlay
  - PWA generation via `vite-plugin-pwa`
  - Sitemap generation
  - SVG imports via `vite-plugin-svgr`
  - EJS-based HTML templating
- The app dev server defaults to port `3000` unless overridden by `VITE_APP_PORT`.

## Source Of Truth

- Versions and commands are verified from:
  - root `package.json`
  - `excalidraw-app/package.json`
  - `packages/excalidraw/package.json`
  - `vitest.config.mts`
  - `excalidraw-app/vite.config.mts`