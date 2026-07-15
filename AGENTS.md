# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single **Atlassian Forge app** ("Forge Access Example"): a Jira `jira:globalPage`
with a React **Custom UI** frontend (`static/hello-world/`, Create React App) and a Forge
**resolver** backend (`src/index.js`). There is no local database and no local backend server —
the resolver runs on Atlassian's Forge platform, not locally.

### Layout
- `static/hello-world/` — React Custom UI (built to `static/hello-world/build`, referenced by `manifest.yml`).
- `src/index.js` — Forge resolver functions (`getFilter`, `getUsers`) that call the Jira REST API.
- `manifest.yml` — Forge app definition (modules, resolver, scopes).

### Dependencies (installed by the startup update script)
- Root deps: `npm ci` (from repo root).
- Frontend deps: `npm ci --prefix static/hello-world --legacy-peer-deps`.
  - `--legacy-peer-deps` is **required**: `@atlaskit/css-reset` declares a peer of `react@^16` while
    the app uses `react@17`. Plain `npm install`/`npm ci` fail with an `ERESOLVE` peer conflict.

### Node versions (gotchas)
- `.nvmrc` pins **Node 16**. The frontend build and dev server also work on the default Node (18/20/22).
- The **Forge CLI requires Node 22.x/24.x** (it fails on Node 16 due to `undici`). Use `nvm use 22`/`24` for `forge`.
- PATH gotcha: `/exec-daemon/node` shadows any `nvm`-selected Node in `PATH`. After `nvm use <v>`,
  prepend it explicitly if needed: `export PATH="$NVM_BIN:$PATH"`.

### Build / Lint / Run
- Build UI: `cd static/hello-world && npm run build` (runs CRA's built-in ESLint; the trailing
  `&& touch ../../src/index.js` re-triggers Forge backend bundling).
- Lint: there is **no standalone ESLint config at the repo root** — linting happens via `react-scripts`
  (CRA) during `build`/`start`. `forge lint` validates `manifest.yml` (run
  `forge settings set usage-analytics false` first to avoid an interactive prompt in non-TTY shells).
- Run UI dev server: `cd static/hello-world && npm start` → serves at `http://localhost:3000`.

### Important: the app cannot fully run outside Atlassian
`@forge/bridge` throws `BridgeAPIError` at import time when `window.__bridge` is absent, so loading
`http://localhost:3000` directly renders a **blank page** (check DevTools console for the error).
This is by design — Forge Custom UI apps only work inside an Atlassian product. To actually render
and exercise the app end to end you need the **Forge CLI authenticated** (`forge login` with an
Atlassian account email + API token) and a **Jira Cloud developer site**, then either:
- `forge tunnel` (live local dev against the installed app), or
- `forge deploy` + `forge install`.

`forge lint` currently reports `manifest.yml` is missing a required `runtime` property; this is a
pre-existing app-code issue (do not "fix" as part of environment setup).
