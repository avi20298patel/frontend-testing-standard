# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is

`frontend-testing-standard` is an early-stage **Turborepo + pnpm monorepo scaffold**. Workspace globs are defined in `pnpm-workspace.yaml` (`packages/*`, `apps/*`, `examples/*`), but **no workspace packages/apps/examples exist yet** — only root tooling (Turborepo + Prettier). See `docs/ROADMAP.md` for the planned CLI / Jest config / templates work.

### Environment / tooling

- Node.js and `pnpm` (v10.x) are available in the environment. The update script runs `pnpm install`.
- Standard commands live in the root `package.json` (`build`, `dev`, `lint`, `test`, `format`). Prefer those; don't duplicate them elsewhere.

### Non-obvious gotchas

- **`packageManager` must be a full semver.** Turborepo refuses to resolve the workspace if `package.json`'s `packageManager` field isn't a complete version (e.g. `pnpm@10.33.3`, not `pnpm@10`). A partial version makes every `turbo` command fail with `invalid_package_manager_field`.
- **"No tasks were executed" is expected, not a failure.** Because there are currently zero workspace packages, `pnpm build|test|lint|dev` succeed (exit 0) while reporting `Running <task> in 0 packages`. Once packages are added under `packages/*` etc., turbo will discover and run their scripts automatically.
- Turborepo writes a local cache to `.turbo/` (gitignored). Do not commit it.
