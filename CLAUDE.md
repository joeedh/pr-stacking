# CLAUDE.md

## Document locations

- Design docs go in `docs/`
- Research reports go in `docs/research/`
- Plans go in `docs/plans/`

## Comments

- **Permanent comments must not exceed 4 lines.** The exception is one longer block per ~500
  lines of file (e.g. a file/module header or a section banner explaining a non-obvious
  algorithm).
- **Temporary comments may be longer, but must start with `CLAUDENOTE`** so they can be
  stripped later. Anything explaining in-progress work, a workaround, or a note to a future
  reader that is not meant to ship permanently goes in a `CLAUDENOTE` comment.

## Documentation upkeep

- Maintain a running debugging guide and lessons learned in `docs/debugging.md`. Add to it
  whenever a non-obvious bug is diagnosed — symptom, root cause, and how it was found.
- **At the completion of a plan**, update the relevant documentation and this file, and create
  any new design docs the work made necessary. A plan is not done until the docs match reality.

## Stack

- **Language:** TypeScript. Typecheck with **native `tsgo`** (not `tsc`).
- **Package manager:** `pnpm`.
- **Lint:** ESLint. **Format:** `@pathtx/prettier` (a fork of prettier) — not upstream prettier.
- **Bundle:** `esbuild`.
- **Test:** `vitest` for unit and integration tests. CLI tests run against real temporary git
  repos plus the mock forge provider. Desktop e2e (later) uses WebdriverIO against the
  chromedriver that ships with nw.js.
- **Desktop app:** nw.js shell.
- **Git access:** shell out to the `git` binary (no native bindings for now). **Minimum git
  2.34.** History rewriting runs in a shared hidden worktree at `.git/prstack/worktree`, never in
  the user's checkout.

## Project shape

A PR stacking system: a core library, a `prstack` CLI, and (later) an nw.js desktop viewer.
Forge access goes through a provider interface; a **mock provider** exists for dry-run and
testing. Real Gitea / GitHub / GitLab providers are deferred until the core, CLI, and desktop
plans are complete. See `docs/stacking-system-design.md`.
