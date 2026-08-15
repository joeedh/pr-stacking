# Phase 0 — Repo & toolchain scaffold

**Goal:** an empty but fully wired workspace that typechecks, lints, formats, bundles, and runs
tests against a real throwaway git repo. No product code.

Prereqs: none. Blocks: everything.
Review that shaped this plan:
[`2026-08-15-plan-pressure-test.md`](../research/2026-08-15-plan-pressure-test.md).

## 0.1 Workspace layout

```
package.json                # root, private, workspace scripts only
pnpm-workspace.yaml
tsconfig.base.json
packages/core/              # @prstack/core   — model, git layer, metadata, restack
packages/cli/               # prstack         — command surface, bin entry
packages/testkit/           # @prstack/testkit — temp-repo fixtures, shared test helpers
apps/desktop/               # nw.js shell (empty stub in this phase)
docs/
```

Tasks:
- [ ] `pnpm-workspace.yaml` covering `packages/*` and `apps/*`.
- [ ] Root `package.json`: `private: true`, `packageManager` pinned, no dependencies of its own.
- [ ] Each package gets `package.json` + `tsconfig.json` extending `tsconfig.base.json`.
- [ ] `packages/cli` depends on `@prstack/core` via `workspace:*`.
- [ ] ESM only (`"type": "module"`), Node 20+ engine floor.

## 0.2 TypeScript / tsgo

- [ ] `tsconfig.base.json`: `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`,
      `verbatimModuleSyntax`, `moduleResolution: "bundler"`, `target: ES2022`, `noEmit`.
- [ ] Install `@typescript/native-preview`; `pnpm typecheck` runs **`tsgo --noEmit`** across the
      workspace (per-package project references if tsgo handles them cleanly; otherwise one
      root-level solution tsconfig listing all packages).
- [ ] Keep `typescript` as a devDependency regardless — declaration emit and project references
      have historically been the last capabilities to land in the native preview, and §0.4 depends
      on one of them. Plan for `tsc` as the emit path and treat tsgo-only as an upgrade.
- [ ] Record in `docs/debugging.md` any tsgo-vs-tsc divergence found while wiring this up —
      tsgo is native and newer, and a divergence is exactly the kind of thing the log is for.

## 0.3 Lint & format

- [ ] ESLint flat config (`eslint.config.js`) at the root, typescript-eslint with type-aware
      rules on `packages/**`.
- [ ] Custom-ish rules worth turning on: `no-floating-promises`, `no-misused-promises`,
      `consistent-type-imports`, `no-restricted-imports` banning deep cross-package imports
      (`@prstack/core/src/**`).
- [ ] `@pathtx/prettier` as the formatter (**not** upstream prettier). Config in
      `.prettierrc`; disable ESLint stylistic rules that would fight it.
- [ ] `pnpm format` / `pnpm format:check`.

## 0.4 Bundling

- [ ] `esbuild` script (`scripts/build.mjs`) producing:
  - `packages/cli/dist/prstack.js` — ESM bundle, `platform: node`, shebang banner, sourcemap.
  - `packages/core/dist/index.js` — library bundle (consumed by the desktop app).
- [ ] `bin` field in `packages/cli/package.json` pointing at the bundle.
- [ ] Type declarations: emit `.d.ts` separately (`tsc --emitDeclarationOnly`, or tsgo once it
      supports it) since esbuild does not produce them.
- [ ] Packaging/distribution (npm vs. single-file executable) is **deferred** — the bundle is
      enough for local `pnpm link` use.

## 0.5 Test harness

- [ ] `vitest` at the root with a workspace config; `pnpm test`, `pnpm test:watch`.
- [ ] `packages/testkit`:
  - `makeTempRepo()` — isolated temp dir, `git init -b main`, `user.name` / `user.email` /
    `commit.gpgsign=false` set **locally**, returns a handle with helpers
    (`commit(file, contents, msg)`, `branch()`, `sha(ref)`, `run(...args)`).
  - `makeRemote()` — a bare repo to push to, for lease/CAS tests.
  - Teardown deletes the temp dir unless `PRSTACK_KEEP_TMP=1`.
- [ ] **Git version floor:** assert `git >= 2.34` once at suite start with a clear message. A
      stale git otherwise surfaces as an inexplicable parse failure several layers up. (2.34
      covers `git init -b` at 2.28, `--force-if-includes` at 2.30, and `GIT_CONFIG_GLOBAL` at
      2.32 — all of which the later phases rely on.)

### Environment hygiene

This matters more than it sounds. A developer's global config or a stray credential prompt will
corrupt results non-obviously, and the credential cases **hang CI** rather than failing it.

- [ ] Clear `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_OBJECT_DIRECTORY`, `GIT_CONFIG_*`.
- [ ] `GIT_CONFIG_GLOBAL` → an **empty temp file** (not `/dev/null`; the empty file behaves
      identically on both platforms with no special-casing) and `GIT_CONFIG_NOSYSTEM=1` — the
      system gitconfig is a separate file from the global one and is otherwise still read.
- [ ] Override **both** `HOME` and `USERPROFILE`; Git for Windows finds `.gitconfig` through both.
- [ ] `GIT_TERMINAL_PROMPT=0`, `GIT_ASKPASS=true`, `SSH_ASKPASS=true`, and a `GIT_SSH_COMMAND`
      with `BatchMode=yes`. Without these, a test that unexpectedly touches a remote hangs; on
      Windows it can raise a credential dialog on a CI runner nobody is watching.
- [ ] Neutralize `init.templateDir` and `core.hooksPath` — a developer with global hooks gets them
      copied into every `git init` fixture.
- [ ] Set locally in each fixture: `core.autocrlf=false`, `core.safecrlf=false`,
      `core.longpaths=true`, `gc.auto=0`.
- [ ] One smoke test: create a temp repo, commit, assert `git log` shows it — proving the
      fixture works on Windows and POSIX.

## 0.6 Entry points & CI

- [ ] `pnpm check` = `typecheck && lint && format:check && test`.
- [ ] GitHub Actions workflow running `pnpm check` on Ubuntu **and Windows** (Windows is a
      first-class target here; path and line-ending bugs must fail in CI, not on the user).
- [ ] `.gitignore`, `.editorconfig` (LF, `git config core.autocrlf` left alone).

## Done when

`pnpm check` passes from a clean clone on both Linux and Windows CI, the smoke test exercises a
real temp git repo, and the fixture environment is provably sealed from the developer's global
git configuration.
