# Excalidraw Development Setup

This document describes the practical onboarding flow for contributing to this repository, from cloning the monorepo to opening your first pull request.

## What You Are Setting Up

Excalidraw is a Yarn workspaces monorepo with three main workspace groups:

- `excalidraw-app/` for the hosted app and app-specific features
- `packages/*` for reusable editor/runtime packages
- `examples/*` for integration examples

During local development, the app resolves internal packages directly to source via Vite aliases, so changes in `packages/*` are picked up without publishing intermediate package builds.

## Prerequisites

Recommended local toolchain:

- Git
- Node.js 20.x to match CI as closely as possible
- Corepack enabled so you can use the repository-pinned Yarn Classic version

Minimum supported Node version from the repository manifests is `>=18`, but Node 20 is the safer default because GitHub Actions runs on Node 20.

## 1. Fork And Clone

If you plan to contribute upstream, fork the repository on GitHub first, then clone your fork.

```bash
git clone git@github.com:<your-user>/excalidraw.git
cd excalidraw
git remote add upstream git@github.com:excalidraw/excalidraw.git
```

If you prefer HTTPS:

```bash
git clone https://github.com/<your-user>/excalidraw.git
cd excalidraw
git remote add upstream https://github.com/excalidraw/excalidraw.git
```

Verify remotes:

```bash
git remote -v
```

Expected result:

- `origin` points to your fork
- `upstream` points to `excalidraw/excalidraw`

## 2. Enable The Expected Package Manager

The root manifest pins `yarn@1.22.22` via the `packageManager` field.

```bash
corepack enable
corepack prepare yarn@1.22.22 --activate
yarn --version
node --version
```

If `corepack` is unavailable, install Yarn Classic manually, but keeping the version aligned with the repo reduces avoidable differences.

## 3. Install Dependencies

Install from the repository root so all workspaces are bootstrapped together.

```bash
yarn install
```

Notes:

- This installs root dependencies and workspace dependencies.
- The root `prepare` script installs Husky hooks automatically.
- `node_modules/` is intentionally ignored and should not be committed.

## 4. Start The App Locally

The usual local entry point is the hosted app in `excalidraw-app/`.

```bash
yarn start
```

What this does:

- delegates to `excalidraw-app/start`
- ensures dependencies are available for the app workspace
- starts the Vite dev server
- opens the browser automatically

Default local URL:

- `http://localhost:3000`

You can override the port through an env var in one of the ignored local env files:

```bash
VITE_APP_PORT=3001 yarn start
```

Useful local env file names already ignored by Git:

- `.env.local`
- `.env.development.local`
- `.env.production.local`
- `.env.test.local`

For most editor work, no extra secrets are required just to boot the app. Some product integrations are env-backed, so specific features may need additional configuration depending on what you are testing.

## 5. Understand Where To Make Changes

Use this split when deciding where your change belongs.

### `packages/excalidraw/`

Use this for reusable editor behavior and UI that should ship in the npm package.

Examples:

- tools and interactions
- canvas rendering behavior
- action system changes
- export/import logic that belongs to the editor package

### `excalidraw-app/`

Use this for app-owned features and product shell logic.

Examples:

- collaboration flows
- share/export-to-backend flows
- app chrome and app-specific onboarding
- Firebase-backed or URL-driven app behavior

### `packages/common`, `packages/element`, `packages/math`, `packages/utils`

Use these when your change belongs in a lower-level internal dependency rather than the top-level editor package.

### `examples/*`

Use these to validate integration behavior from a consumer perspective.

## 6. Create A Feature Branch

Sync from upstream before starting, then branch from the latest `master`.

```bash
git fetch upstream
git checkout master
git pull upstream master
git checkout -b <type>/<short-description>
```

Example branch names:

- `fix/arrow-binding-regression`
- `feat/library-sidebar-shortcuts`
- `docs/dev-setup-guide`

## 7. Make Changes And Validate Them Locally

Choose the lightest useful validation for the change, then run the broader set before opening a PR.

Core commands from the repository root:

```bash
yarn test:typecheck
yarn test:code
yarn test:other
yarn test:app --watch=false
```

What they cover:

- `yarn test:typecheck`: TypeScript type checking
- `yarn test:code`: ESLint
- `yarn test:other`: Prettier formatting check
- `yarn test:app --watch=false`: Vitest test run without watch mode

If your change updates snapshots, use:

```bash
yarn test:update
```

For a broader pre-PR sweep, use:

```bash
yarn test:all
```

CI alignment visible in this repo today:

- push tests run `yarn test:app`
- pull request lint runs `yarn test:other`, `yarn test:code`, and `yarn test:typecheck`

## 8. Formatting And Pre-commit Behavior

The repository uses lint-staged and Husky.

On staged files:

- `*.{js,ts,tsx}` are auto-fixed with ESLint
- `*.{css,scss,json,md,html,yml}` are formatted with Prettier

That helps, but do not rely on pre-commit hooks as the only validation step. Run the relevant root commands explicitly before pushing.

## 9. Sanity-check Common Contribution Scenarios

### Editor/package change

Typical loop:

1. Run `yarn start`
2. Edit files in `packages/*`
3. Verify behavior in the local app
4. Run typecheck, lint, format check, and tests as needed

### App-specific change

Typical loop:

1. Run `yarn start`
2. Edit files in `excalidraw-app/*`
3. Verify the hosted app behavior locally
4. Run the same validation set before PR

### Example/integration check

If you need to validate the browser example against freshly built packages:

```bash
yarn start:example
```

This builds internal packages first, then starts the `examples/with-script-in-browser` app.

## 10. Commit Your Changes

Stage only the files that belong to the change.

```bash
git status
git add <files>
git commit -m "docs: add development setup guide"
```

Use a commit message that is specific enough to understand the change from history without opening the diff.

## 11. Push And Open Your First PR

Push your feature branch to your fork:

```bash
git push -u origin <type>/<short-description>
```

Then open a pull request from your fork into `excalidraw/excalidraw:master`.

Important detail: this repository enforces semantic PR titles.

Use titles such as:

- `fix: prevent duplicate history entries`
- `feat: improve library sidebar keyboard flow`
- `docs: add developer onboarding guide`

For the PR description, include at least:

- what changed
- why it changed
- how you validated it locally
- screenshots or recordings for UI changes when useful

## 12. Keep Your Branch Current During Review

If `master` moves while your PR is open:

```bash
git fetch upstream
git checkout master
git pull upstream master
git checkout <your-branch>
git rebase master
git push --force-with-lease
```

Use `--force-with-lease`, not a blind force push.

## Troubleshooting

### Dependency state is broken

Try the repository-provided clean install path:

```bash
yarn clean-install
```

This removes workspace `node_modules` directories and reinstalls everything.

### Build artifacts are stale

```bash
yarn rm:build
```

### You need a production-like local build

```bash
yarn build
yarn start:production
```

### Dev server port 3000 is already occupied

```bash
VITE_APP_PORT=3001 yarn start
```

## Minimal First-PR Checklist

- Repository cloned from your fork
- `upstream` remote configured
- Node and Yarn versions aligned
- Dependencies installed from repo root
- Change made in the correct workspace
- Local app verified with `yarn start`
- Relevant checks run from repo root
- Branch pushed to your fork
- PR opened against `master`
- Semantic PR title used
