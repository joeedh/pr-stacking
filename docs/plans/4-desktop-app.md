# Phase 4 — Desktop app (nw.js)

**Goal:** a GUI peer to the CLI — same core library, same metadata store, no second source of
truth — for viewing and manipulating stacks.

Prereqs: [Phase 3](./3-cli.md). Design reference:
[`stacking-system-design.md`](../stacking-system-design.md) §9.
Review that shaped this plan:
[`2026-08-15-plan-pressure-test.md`](../research/2026-08-15-plan-pressure-test.md).

## 4.1 Shell & process model

- [ ] nw.js SDK build for development, normal build for distribution (packaging itself is
      deferred — dev-mode launch is enough for this phase).
- [ ] Node context loads `@prstack/core` directly; the browser context is pure UI and talks to
      it over a **narrow typed IPC surface** — one `invoke(op, args)` channel mirroring the
      Phase-1 ops API.
- [ ] "No git or fs from the browser context" must be **enforced, not asserted**: nw.js grants the
      browser context node access by default. Name the manifest settings that actually prevent it
      (`nodejs: false` on the UI window, `node-remote` scoped to nothing, UI loaded from a
      restricted origin), and add a test that `require` is undefined in the UI context.
- [ ] Long operations stream progress via the ops-layer `onProgress` callback (Phase 1 §1.8) and
      are cancellable via its `AbortSignal`; the window must never block on a rebase. Both
      affordances exist in the core precisely because this phase needs them.
- [ ] Cancellation lands at step boundaries only — the app must not offer a "stop" that can
      interrupt a rebase mid-flight.
- [ ] Repo picker: recent repos list, validate it is a git repo with a `prstack` config.

## 4.2 UI

- [ ] **Stack tree view** — the primary surface. Renders the tree (not just a list), each node
      showing branch, PR number + state, drift indicator, ahead/behind vs. parent.
- [ ] **Drag to reparent / reorder** — dropping a node onto a new parent calls `move`. Show the
      resulting restack plan before applying; this operation rewrites history and should never be
      a silent single click.
- [ ] Action buttons per node and per stack: restack, submit, sync, checkout, undo.
- [ ] **Conflict state** — when a restack or absorb stops, the UI shows the conflicted files and
      the continue/abort choice. Do not attempt in-app conflict resolution in v1; open the user's
      editor. Note the conflict is in the **hidden worktree** (Phase 1 §1.2), so the paths shown
      must be the ones the user should actually open.
- [ ] **Metadata history view** — the meta branch's commit log is a free audit trail; render it
      and allow restoring a snapshot from `refs/prstack/undo/`. Undo snapshots are per-clone, so
      the view must say so rather than implying it can reverse a collaborator's work.
- [ ] Surface unpushed offline metadata changes (Phase 1 §1.4) — a provisional local meta ref must
      never be invisible in the GUI.
- [ ] Diff view per entry (read-only) if time permits; otherwise link out.

## 4.3 Cross-cutting

- [ ] Watch `.git` refs + the meta ref and refresh; the CLI and the app will be used in the same
      repo simultaneously, and a stale tree that silently applies a `move` is a data-loss bug.
- [ ] All mutations go through the **same repo lock** as the CLI (Phase 1 §1.2). When the lock is
      held, the UI shows which operation holds it rather than failing opaquely — this is the
      concurrent-use case the lock was added for.
- [ ] All writes go through the same CAS loop; on a rejected metadata push the UI refreshes and
      asks the user to retry rather than forcing.
- [ ] Dark/light theming, keyboard navigation of the tree.

## 4.4 Tests

- [ ] Unit tests for the view-model layer (tree layout, drift computation) in vitest, no browser.
- [ ] **WebdriverIO e2e** against the chromedriver bundled with nw.js:
  - launch against a seeded temp repo + mock forge
  - build a stack from the GUI, reparent by drag, restack, submit — assert the resulting refs
    and metadata on disk, not just the DOM
  - conflict path: seed a conflicting change, drag-reparent, assert the conflict UI and that
    abort restores the prior refs
  - lock path: hold the repo lock from a second process, assert the UI reports the holder
  - isolation: assert `require`/`process` are unavailable in the UI context
- [ ] e2e runs in CI on Linux under **`xvfb`** — nw.js has no true headless mode, and this is the
      first thing that fails on a runner.

## 4.5 Docs

- [ ] `docs/desktop-app.md` — architecture, IPC surface, how to run in dev mode.
- [ ] Append any nw.js/chromedriver gotchas to `docs/debugging.md` as they are found — this is a
      less-travelled toolchain and the log will earn its keep here.

## Done when

A stack can be built, reparented, restacked, and submitted end-to-end from the GUI against the
mock forge, with the e2e suite asserting on-disk refs and metadata, and the UI context provably
unable to reach node.
