# db-backup project guidelines

`@andrewpopov/db-backup`: database backup manager. SQLite (`sqlite3 .backup`, optional gzip) and Postgres (`pg_dump --format=custom`), retention (age-tier, keep-last, keep-days, GFS), rclone/S3/Drime replication, optional `gpg` encryption, restore, freshness checks and `install-schedule`. CommonJS, plain JavaScript with a hand-written `src/index.d.ts`. Fleet rules live in `packages-meta`; personal workflow rules load from `~/proj/CLAUDE.md`.

## Commands and gates

Run tests and checks through `lane run --repo db-backup -- <cmd>` (`~/proj/CLAUDE.md`, *Tests and lanes*).

| Command | What it does |
|---|---|
| `npm test` | `vitest run` (files in `src/__tests__/`) |
| `npm run verify:types` | `tsc --noEmit -p tsconfig.types.json`; checks `src/index.d.ts` |
| `npm run verify:pack` | `node scripts/verify-pack.mjs` |
| `npm run verify:bins` | `release-kit verify-bins` |
| `npm run verify` | verify:types, test, verify:pack, verify:bins, `npm audit --omit=dev --audit-level=high` |
| `npm run release:note` | writes a patch-note fragment; also `release:notes`, `release:bump`, `release:cut`, `release:check`, `release:hygiene` (`release-kit`; follow `RELEASING.md`) |
| `npm run hooks` | once per clone: sets `core.hooksPath` to `.githooks` |

`.githooks/pre-push` is the local gate; there is no server-side CI.

## Architecture rules

The numbered rules and the test that guards each are in [`docs/architecture/rules.md`](../docs/architecture/rules.md). Layout:

- `src/index.js`: everything public, plus the CLI (`runCli`, `runParsedCli`). `module.exports` at its end is the whole API.
- `src/cli.js`: thin bin wrapper around `runCli`.
- `src/storage.js` (manifest, directory helpers), `src/s3-remote.js` (SigV4 S3), `src/drime.js` (Drime remote, audit, fetch), `src/remote-retention.js`, `src/schedule.js` and `src/crontab.js` (`install-schedule`).
- `src/index.d.ts`: hand-written types; keep it in step with `module.exports` and the function parameters.

## Conventions

- Keep the public API surface deliberate: every export is a compatibility commitment. Follow the release flow in `RELEASING.md` (patch-note fragments, version gates) for any user-visible change.
- A change to any command that deletes or overwrites updates the README table `## What each command deletes or overwrites` in the same change.
- A new export goes in `module.exports`, `src/index.d.ts` and the README `## API` section together.
- Destructive paths fail closed: refuse and keep the data rather than guess (see the rules).
- Credentials come from the environment, never CLI flags.
- Edit JavaScript as JavaScript; no `any` in `.d.ts`.
