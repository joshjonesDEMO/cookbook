# AGENTS.md

## Cursor Cloud specific instructions

This repo (Cursor Cookbook) is a loose monorepo. There is **no root `package.json`** and no shared workspace — each example under `sdk/` is a self-contained pnpm project with its own `pnpm-lock.yaml`, so install/run per-project (e.g. `pnpm --dir sdk/quickstart install`). Node 22 is used; `pnpm` resolves to `10.9.0` via corepack from each project's `packageManager` field.

### Services / examples
Standard per-project commands live in each project's `README.md` and `package.json` scripts. Non-obvious notes:

- **`sdk/coding-agent-cli` needs Bun**, not Node (OpenTUI uses `bun:ffi`). Bun is installed at `~/.npm-global/bin/bun` and put on `PATH` via `~/.bashrc`. The official installer at `bun.sh` is **blocked by network egress** here — install Bun via the npm package instead (`npm install -g bun --prefix "$HOME/.npm-global"`), which the update script does as a guard.
- **Next.js apps**: `sdk/app-builder` (`pnpm dev` → :3000) and `sdk/agent-kanban` (`pnpm dev` → :3000; use `pnpm dev --port 3001` to run both at once). They boot **without** a key; the Cursor API key is entered in the in-app onboarding UI and stored under `~/.app-builder` / `~/.agent-kanban`.
- Lint (`pnpm lint`, eslint) exists **only** on the two Next.js apps. `quickstart`, `dag-task-runner`, and `coding-agent-cli` have `pnpm typecheck` instead. **No project defines a `test` script.**

### CURSOR_API_KEY is required for real agent runs
Every SDK example ultimately calls the Cursor agent API and needs a `CURSOR_API_KEY` (`crsr_...`) to do real work: `quickstart`, `coding-agent-cli`, and `dag-task-runner` read it from the environment; `app-builder` and `agent-kanban` take it via their onboarding UI. This key is **not** present in the cloud environment by default — add it as a secret (or paste it into the app UIs) before running end-to-end agent flows.

- No-key smoke test that exercises real code: `pnpm --dir sdk/dag-task-runner init-canvas` parses the example DAG, topo-sorts it, and writes `.canvas/dag-example.canvas.tsx` (no API key needed).

### Not part of dev setup
`self-hosted-cloud-agent/` is infrastructure (Docker + Terraform + Helm, driven by a `Makefile`), and `hooks/` are copy-in shell/`.mjs` examples — neither is a Node app to install or run for local development.
