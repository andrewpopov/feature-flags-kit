# feature-flags-kit project guidelines

Framework- and DB-agnostic feature flags: a pure evaluator with fixed precedence (store, then environment, then registry default), a typed registry where an unknown key is a compile error, and sync (live reads) and async (cached snapshot, last-known-good) front ends. Zero runtime dependencies.

## Commands and gates

Run everything through `lane run --repo feature-flags-kit --lane default -- <cmd>` (`~/proj/CLAUDE.md`, *Tests and lanes*); the pre-push hook below runs bare, as the fast kit packages do.

| Command | What it does |
|---|---|
| `npm ci` | install from the lockfile |
| `npm run hooks` | once per clone: `git config core.hooksPath .githooks` |
| `npm run typecheck` | `tsc --noEmit -p tsconfig.typecheck.json` |
| `npm test` | `vitest run` (one file: `npx vitest run src/__tests__/<name>.test.ts`) |
| `npm run compile` | `tsc` into the committed `dist/` |
| `npm run verify:dist-fresh` | fails when `dist/` is stale against `src/` |
| `npm run verify:pack` | packs the tarball, installs it in a throwaway project, checks CJS and ESM named exports |
| `npm run verify` | the typecheck, test, compile, `verify:dist-fresh` and `verify:pack` rows above in one chain; the gate before calling work done |

`.githooks/pre-push` runs `npm install --prefer-offline` (fails if the lockfile changes), `deploy-kit verify-pins`, then `npm run verify`. `git push --no-verify` is the only bypass; use it for a WIP or docs-only branch, never to get past a red check.

Release: a change touching `src/` ships a fragment (`npm run release:note -- --kind <kind> --slug <slug> --summary "..."`; `npm run release:hygiene -- --base origin/main` checks it); `npm run release:cut` bumps the version and `CHANGELOG.md`. Steps in `RELEASING.md`.

## Architecture rules

- `evaluateFlags` is the one evaluator; both front ends delegate to it. It is pure and never throws.
- A store `load()` that throws is an outage, not "no flags": `onStoreError` fires, health degrades, and each flag's `onStoreError` policy applies. A malformed blob throws for the same reason (corruption must not look like an empty store).
- Registries reject keys that normalize to the same environment variable unless the variable is listed in `allowEnvKeyAliases`.
- `seedMissing` is atomic and never overwrites; seeding is never `load()` then `set()` (a lost-update race). A blob `write(mutate)` must be atomic.
- Snapshots are frozen; nothing reachable from one can mutate retained last-known-good state.
- No driver is imported: `SqlDriver` and `BlobDriver` are structural, and apps own their table migration (`FEATURE_FLAGS_SCHEMA_SQL`).
- `async` reloads commit newest-first only; a slow older refresh never overwrites a newer one.

## Conventions

- TypeScript, `src/` compiled to `dist/` with `tsc`; `dist/` is committed and `verify:dist-fresh` enforces it, so run `npm run compile` after any `src/` edit.
- Tests: `src/__tests__/*.test.ts` (vitest).
- Every export is a compatibility commitment: add it to `src/index.ts`, and to the README `## API` in the same change.
- Adapters live in `src/adapters/`, tested in `src/__tests__/adapters/`.

## Pointers

- Public API, defaults and errors: `README.md` `## API` (source: `src/index.ts`).
- `CONTRIBUTING.md`, `RELEASING.md`, `.changes/README.md`: contribution and release mechanics.
- Fleet boundaries and catalog entry: `packages-meta`; code standards: `agent_brain/knowledge/shared-package-standards.md`.
- Personal workflow standards load from `~/proj/CLAUDE.md`; this file does not restate them.
