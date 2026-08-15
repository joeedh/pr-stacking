# Master Task List

The top-level sequencing document for the PR stacking system. Each phase links to a detailed
plan; **plans are written just before their phase starts**, not up front.

Design reference: [`docs/stacking-system-design.md`](../stacking-system-design.md)
Debugging notes: [`docs/debugging.md`](../debugging.md)
Plan review: [`docs/research/2026-08-15-plan-pressure-test.md`](../research/2026-08-15-plan-pressure-test.md)
— all five plans were revised against it on 2026-08-15.

## Ground rules

- Tree-shaped stacks (multiple children per parent) are **in scope for v1**.
- Git access shells out to the `git` binary.
- Only the **mock forge provider** is implemented in the initial phases. Gitea, GitHub, and
  GitLab providers are deferred until Phases 0–3 are complete.
- Stack: TypeScript, `tsgo` typecheck, `pnpm`, ESLint + `@pathtx/prettier`, `esbuild` bundling,
  `vitest` tests, nw.js desktop shell. See [`CLAUDE.md`](../../CLAUDE.md).

## Phases

### Phase 0 — Repo & toolchain scaffold
**Plan:** [`0-toolchain.md`](./0-toolchain.md)

pnpm workspace layout (`packages/core`, `packages/cli`, `apps/desktop`), `tsgo` typecheck
script, ESLint + `@pathtx/prettier` config, `esbuild` bundle scripts, `vitest` setup with a
temp-git-repo fixture helper, CI-able `pnpm check` entry point.

**Done when:** an empty workspace typechecks, lints, formats, bundles, and runs a trivial test
on a real throwaway git repo.

---

### Phase 1 — Core library: model, metadata, git layer
**Plan:** [`1-core-library.md`](./1-core-library.md)

- Stack/entry data model incl. the recorded `base` SHA; tree traversal utilities.
- Git command layer (shell-out, typed results, `PRSTACK_DEBUG_GIT` tracing, ref-name validation).
- Execution environment: the shared hidden worktree, the repo lock, and three-layer config.
- Metadata store on the orphan `prstack/meta` branch: sharded per-entry JSON, read/write
  without checking out, compare-and-swap via plain push, offline replay log, local cache.
- Ref snapshots under `refs/prstack/undo/` (encoded names) and restore.
- Restack engine: topological `rebase --onto` using recorded bases, ancestry precondition
  checked before every step, resumable across conflicts.
- `absorb`: the full trailer-distribution algorithm, including the commit-tagged-for-an-ancestor
  case.

**Done when:** stacks can be created, reparented, reordered, absorbed into, and restacked
entirely offline, with tree cases and conflict-resume covered by tests, and with no operation
moving the user's checkout or working tree.

---

### Phase 2 — Mock forge provider + submit/sync
**Plan:** [`2-mock-forge.md`](./2-mock-forge.md)

- Forge provider interface (`resolvePR / getParent / setParent / createPR / getState / …`)
  with a declared capability set.
- Mock provider: in-memory or JSON-file backed, scriptable failure injection (retarget
  unsupported, lease conflicts, PR auto-close on base deletion), deterministic for tests.
- `submit` (bottom-up create + retarget + stack comment) and `sync` (merged detection, retarget
  children before cleanup, drop squashed commits via recorded base).

**Done when:** a full stack lifecycle — build, submit, merge bottom entry, sync, resubmit —
runs green against the mock, including the tree case.

---

### Phase 3 — CLI
**Plan:** [`3-cli.md`](./3-cli.md)

Command surface from the design doc (`init/new/list/log/status/checkout/absorb/move/reorder/
split/squash/restack/submit/sync/adopt/undo/doctor`), `--json` on every command, stable exit
codes, and the agent-facing bits: `Stack-Entry:` commit trailers, `absorb`, `whose <path>`.

**Done when:** Claude Code can drive a complete stack through the CLI using only `--json`
output, without checking out branches.

---

### Phase 4 — Desktop app (nw.js)
**Plan:** [`4-desktop-app.md`](./4-desktop-app.md)

nw.js shell over the core library: stack tree visualization, drag-to-reparent/reorder, restack
and submit actions, metadata-branch history view. Reads the same metadata store as the CLI —
peers, not a second source of truth. WebdriverIO e2e against nw.js's chromedriver.

**Done when:** a stack can be built and manipulated end-to-end from the GUI against the mock
forge.

---

### Deferred — Real forge providers
**Plan:** *(not yet written; blocked on Phases 0–3)*

Gitea, GitHub, GitLab providers behind the Phase 2 interface, auth via `gh`/`glab`/token,
remote-URL detection, per-forge capability quirks (Gitea retarget support, GitHub base-deletion
auto-close, GitLab per-project IIDs, merge queues).

## Resolved decisions

- **Distribution: deferred.** The esbuild bundle plus `pnpm link` is enough until Phase 3 lands;
  npm-package vs. single-file-executable is revisited then.
- **One meta branch per repo** — `refs/heads/prstack/meta`, sharded by stack id inside it. Per-entry
  file sharding already removes the conflict pressure per-stack branches would buy.
- **Per-entry worktrees are not in v1, but one shared hidden worktree is** —
  `.git/prstack/worktree`, used for every rebase and cherry-pick. `rebase --onto` checks out its
  target, so without this every restack and absorb churns the working tree of the very agent that
  Mode B promised never to disturb. Per-entry worktrees remain deferred past Phase 3.
- **Metadata writes are plain pushes.** The meta branch is append-only, so git's non-fast-forward
  rejection *is* the compare-and-swap. `--force-with-lease` (paired with `--force-if-includes`) is
  reserved for the stack branches, where rewriting history is actually the point.
- **Offline writes queue as a mutation replay log**, not a divergent local meta branch.
- **Repo-wide config lives on the meta branch**, with per-clone overrides in `.git/prstack/`. A
  per-clone-only trunk lets two collaborators disagree about a shared stack.
- **Minimum git 2.34**, checked by `doctor` and the test suite.
- **Windows is a first-class target** — CI runs `pnpm check` on Linux and Windows from Phase 0.
