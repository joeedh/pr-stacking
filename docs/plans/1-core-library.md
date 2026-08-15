# Phase 1 — Core library: model, metadata, git layer

**Goal:** the whole stack model works offline. Create, reparent, reorder, restack, absorb, undo —
all without a forge and without the CLI.

Prereqs: [Phase 0](./0-toolchain.md). Design reference:
[`stacking-system-design.md`](../stacking-system-design.md) §2, §3, §5, §6.
Review that shaped this plan:
[`2026-08-15-plan-pressure-test.md`](../research/2026-08-15-plan-pressure-test.md).

## Resolved decisions for this phase

- **One meta branch per repo**: `refs/heads/prstack/meta`, sharded by stack id inside it.
  Simpler to discover (one ref to fetch), and per-entry file sharding already removes the
  conflict pressure that per-stack branches would buy.
- **Per-entry worktrees are out of scope. One *shared hidden worktree* is in scope** —
  `.git/prstack/worktree`, created lazily, used for every rebase and cherry-pick. Rationale in
  §1.2; this is what keeps restack and absorb from churning the user's (or the agent's) working
  tree, which is the entire premise of Mode B.
- **Metadata pushes are plain pushes, not force pushes.** The meta branch is append-only, so
  git's own non-fast-forward rejection *is* the compare-and-swap. See §1.4.
- **Offline writes are a replay log**, not a divergent local branch. See §1.4.
- **Minimum git version: 2.34.** Checked by `doctor` and by the testkit.

## 1.1 Git command layer (`core/src/git/`)

- [ ] `runGit(args, opts)` — spawn (never a shell string; arguments as an array, so paths with
      spaces and `^`/`&` on Windows are safe). `opts` carries `cwd`, `env`, and `signal`.
      Returns `{ stdout, stderr, code }`.
- [ ] **Every wrapper takes a `cwd`** — history-rewriting calls run in the hidden worktree, reads
      run in the main repo. Retrofitting this later touches every call site.
- [ ] **Cancellation:** `runGit` honors an `AbortSignal` by killing the child process. Kill
      semantics differ on Windows (no process group); use `tree-kill`-style termination or spawn
      with `detached: false` and kill the pid directly. Ops only cancel at step boundaries
      (§1.6), never mid-rebase.
- [ ] **Validate every ref/branch name that reaches an argv position.** A branch named `--foo` is
      still parsed as an option even when arguments are passed as an array. Run untrusted names
      through `git check-ref-format --branch` on ingest, and use `--` separators in wrappers that
      accept both revisions and pathspecs.
- [ ] Errors are typed by classification, not by string matching at call sites: `ConflictError`,
      `LeaseFailedError`, `NotFoundError`, `DirtyWorktreeError`, `NonFastForwardError`, `GitError`.
- [ ] **Never treat non-empty stderr as failure** — check the exit code (see `docs/debugging.md`).
- [ ] `PRSTACK_DEBUG_GIT=1` traces argv + cwd + exit code + duration to stderr.
- [ ] Use `-z` / `--null` and porcelain v2 formats wherever available (`status`, `for-each-ref`,
      `ls-tree`) so parsing does not break on odd filenames.
- [ ] Typed wrappers: `revParse`, `mergeBase`, `isAncestor`, `forEachRef`, `catFile`,
      `hashObject`, `mktree`, `commitTree`, `updateRef`, `rebaseOnto`, `cherryPick`, `push`,
      `fetch`, `statusPorcelain`, `logWithTrailers`, `checkRefFormat`, `version`.
- [ ] `version()` parses `git --version` and enforces the 2.34 floor with an actionable message.
      A stale git otherwise surfaces as a bizarre parse failure three layers up.

**Note on `git rebase --update-refs` (2.38):** it rebases intermediate branch refs in one pass,
which resembles a linear restack. We deliberately do **not** use it: it does not handle the tree
case, it does not update our recorded `base` values, and it would give us a second restack code
path to keep correct. Recorded in the plan so it is visibly a decision, not an oversight.

## 1.2 Execution environment (`core/src/env/`)

### Hidden worktree

- [ ] `withWorktree(fn)` — lazily `git worktree add --detach .git/prstack/worktree`, reuse it
      across operations, prune it in `doctor`. All `rebase`, `cherry-pick`, and `reset` calls run
      there.
- [ ] Consequences to honor: the hidden worktree needs its own dirty check; a branch checked out
      in the *main* worktree cannot be checked out in the hidden one (git refuses), so operations
      on the user's current branch must either detach in the hidden tree and `update-ref` the
      branch at the end, or fall back to the main worktree with an explicit warning.
- [ ] `.git/prstack/` is added to `.git/info/exclude` so nothing leaks into the user's status.
- [ ] Escape hatch `prstack.useWorktree=false` for repos where the extra checkout is too
      expensive (huge trees, LFS); the fallback path is the old in-place behavior with a warning
      that the working tree will churn.

### Repo lock

- [ ] A single advisory lock at `.git/prstack/lock` around every mutating operation. The CLI and
      the desktop app *will* run concurrently in the same repo (Phase 4 states this outright), and
      nothing else protects `restack-state.json`, the undo counter, or an in-progress rebase.
- [ ] Lock contents: `{ pid, host, op, startedAt }`. Stale detection by pid liveness plus age;
      `--force-unlock` for the wedged case, with the held-lock details printed.
- [ ] Blocking errors report *which* operation holds the lock, not just "locked".

### Configuration

Three layers, most specific wins:

1. `config.json` at the **root of the meta branch** — shared: default trunk, forge kind, policies.
2. `.git/prstack/config.json` — per-clone overrides.
3. `PRSTACK_*` environment variables.

- [ ] Shared config is what makes multi-user work; a per-clone-only trunk means two collaborators
      can disagree about a shared stack's trunk while the metadata records entries against both.
- [ ] **Trunk resolution:** repo config sets the default; `stack.json` may override it per stack
      (a repo legitimately has stacks against `main` and `release/2.x`). `doctor` flags a stack
      whose trunk is not a real branch.

## 1.3 Model (`core/src/model/`)

- [ ] Types: `Stack`, `Entry`, `EntryState = 'draft' | 'open' | 'merged' | 'closed' | 'abandoned'`,
      `PRRef`, `CommentRef`. `Entry` carries `branch`, `parent`, `base` (SHA), `pr?`,
      `commentRef?`, `state`, `title?`, `body?`.
  - `closed` = the forge closed the PR without merging (a real, reachable state);
    `abandoned` = the user dropped the entry from the stack. They are not the same thing.
- [ ] Zod (or hand-written) schema + `schemaVersion` field on every persisted JSON document.
      Unknown-but-newer version = refuse to write, allow read-only. Cheap now, saves a migration
      crisis later.
- [ ] **Stack ids** are deterministic and offline-safe: `slug(name)` + `-` + the first 6 hex of a
      hash of `(name, creating branch, first entry branch)`. No clocks, no randomness — two users
      offline must not mint the same id, and the id must be stable enough to be a directory name.
      Collision → append a counter and record it.
- [ ] Tree utilities: `childrenOf`, `ancestors`, `descendants`, `topoOrder`, `validateTree`
      (no cycles, single root = trunk, every parent exists, no duplicate branches).
- [ ] Property test: random tree generation → `topoOrder` always yields parents before children.

## 1.4 Metadata store (`core/src/meta/`)

Layout on `prstack/meta`:
```
config.json                          # repo-wide shared config (§1.2)
stacks/<stack-id>/stack.json
stacks/<stack-id>/entries/<branch-slug>.json
```

- [ ] Branch-slug encoding must round-trip; percent-encode to a flat filename and store the true
      `branch` inside the JSON, treating the filename as opaque.
      **Note on case:** percent-encoding does *not* disambiguate `Feature` from `feature`. That is
      harmless here only because these paths live in git **trees** and are never checked out — no
      filesystem ever sees them. It stops being harmless the moment something writes a slug as a
      real filename, so **the `.git/prstack/` cache must key on a hash, never on the slug.**
- [ ] Read without checkout: `git cat-file`/`ls-tree` against the ref. The meta branch must never
      appear in the user's working tree.
- [ ] Write without checkout: `hash-object -w` → `mktree` → `commit-tree` → `update-ref`. Commit
      message describes the operation (`prstack: move auth-tests -> main`) so the ref doubles as
      an audit log.

### Compare-and-swap

- [ ] The meta branch is **append-only**: every mutation builds one commit on top of the observed
      tip. Therefore the write is a **plain `git push origin prstack/meta`** — git's own
      non-fast-forward rejection is the compare-and-swap. Do **not** use `--force-with-lease`
      here: it buys nothing over the default rejection and converts "we computed the wrong parent"
      from a loud rejection into silent destruction of another user's commits.
- [ ] Loop: fetch the meta ref → **reset the local ref to the fetched tip** → replay the mutation
      against that state → commit → push → on non-fast-forward rejection, repeat. Bounded (~5),
      deterministic backoff (no jitter, so tests are reproducible).
- [ ] The mutation is a **function of current state**, never a precomputed tree. This is what makes
      a retry safe.
- [ ] **Batching:** a multi-step operation (restack of six entries) advances the *local* meta ref
      once per step — so a crash is recoverable — and pushes **once** at the end. Six network
      round-trips per restack, each its own chance to lose a race, is the wrong shape.
- [ ] Test seam: an internal `hooks.beforePush` the testkit can await on. Without it the
      "two clones race" tests can only run sequentially and prove nothing (§1.9).
- [ ] Local cache under `.git/prstack/` keyed by the meta commit SHA; always rebuildable.

### Offline

- [ ] Mutations made with no reachable remote are appended to `.git/prstack/pending.jsonl` as
      **mutations** (op + args), not as trees. The local meta ref advances so reads are consistent,
      and is marked provisional.
- [ ] On reconnect: fetch, then replay each pending mutation in order through the normal CAS path,
      then clear the log. A mutation that no longer applies (its entry was deleted by someone else)
      stops the replay with a report and leaves the log intact — never silently dropped.
- [ ] `status` surfaces "N unpushed metadata changes" so an offline divergence is never invisible.

## 1.5 Undo snapshots (`core/src/undo/`)

- [ ] Before any ref-mutating operation, snapshot every stack branch + the meta ref under
      `refs/prstack/undo/<seq>/` (monotonic sequence, not a clock — clocks collide and sort badly).
- [ ] **Snapshot ref names must be encoded, not raw branch names.** Raw names produce
      directory/file conflicts on entirely ordinary stacks: `joe/auth` and `joe/auth/tests` ask git
      for `refs/prstack/undo/7/joe/auth` and `refs/prstack/undo/7/joe/auth/tests`, which cannot
      coexist. `update-ref` refuses, and undo silently stops covering part of the stack. Use the
      §1.4 slug encoding and record the true names in a manifest blob in the snapshot.
- [ ] `listSnapshots()`, `restore(seq)`, and pruning beyond N snapshots (snapshot refs are GC
      roots — they pin every rewritten commit until pruned).
- [ ] Snapshot includes the pre-op HEAD and current branch so restore returns the user's checkout.
- [ ] Undo snapshots are **per-clone** and are never pushed. Document it — "undo" reads as though
      it could reverse a collaborator's operation, and it cannot.
- [ ] Test explicitly with a `a/b` + `a/b/c` branch pair.

## 1.6 Restack engine (`core/src/restack/`)

Per §6: for each child C of X in topological order,
`git rebase --onto <tip of X> <C.base> C`, then `C.base = tip of X`.

- [ ] **Precondition, checked before every step: `isAncestor(C.base, C)`.** If the recorded base is
      not an ancestor of the branch — drift, a half-completed earlier restack, an undo that
      restored refs but not metadata — then `rebase --onto` silently replays *the wrong commit
      range*. There is no error; the branch just ends up with commits that do not belong to it, or
      missing ones that do. Refuse and point at `doctor`. This is the cheapest guard against the
      worst silent corruption in the design.
- [ ] Refuse to start with a dirty worktree (main *or* hidden) or an in-progress rebase. Acquire
      the repo lock.
- [ ] Runs in the hidden worktree (§1.2); **restores the user's original HEAD and branch on
      success**, not only on abort.
- [ ] Skip entries with `state === 'merged'`. A merged entry's children are sync's problem, not
      restack's; restack sees the merged parent's local tip unchanged and correctly does nothing.
- [ ] Persist progress to `.git/prstack/restack-state.json`: the plan, the completed steps, the
      current step. `continue` resumes from git's own rebase state; `abort` runs
      `git rebase --abort` and restores the undo snapshot.
- [ ] Handle "nothing to do" (already up to date) and empty-after-rebase commits without erroring.
- [ ] Update `base` **only after** the rebase for that entry succeeds. A half-updated base is
      worse than a stale one.
- [ ] Emit a progress event per step and check the cancellation signal *between* steps only.
- [ ] Pushes of restacked branches use `--force-with-lease` **paired with `--force-if-includes`**
      (git 2.30+). Bare `--force-with-lease` checks the lease against the remote-tracking ref,
      which any background `git fetch` may already have advanced — the protection is illusory
      exactly when it matters.

## 1.7 Absorb (`core/src/ops/absorb.ts`)

Mode B is the agent workflow, so this gets a real specification rather than a bullet.

### Inputs and range

- [ ] Refuse on detached HEAD; refuse with an in-progress rebase/cherry-pick; require a clean
      worktree; acquire the lock.
- [ ] Let `W` = the branch HEAD points at. `W` may or may not be a stack entry.
  - If `W` **is** entry `E`: range = `E.base..W`.
  - If `W` is **not** an entry: range = `--from <ref>..W`, defaulting to `merge-base(trunk, W)..W`.
- [ ] The computed range is always reported in `--dry-run` output. Getting this wrong silently is
      how absorb eats work.

### Grouping

- [ ] Each commit's `Stack-Entry:` trailer names its destination entry. Two trailers on one commit
      is an error (ambiguous), not a "last wins".
- [ ] A trailer naming a nonexistent entry is an error listing the valid entries.
- [ ] Merge commits in the range are refused — cherry-picking them is not well defined and stack
      branches are linear by construction.
- [ ] Untagged commits: policy `absorb.untagged = error | current | onto`. **Default `error`**,
      reporting each untagged commit. Silently placing an agent's untagged commit on a guessed
      branch is a data-integrity problem, and the agent has `whose` to avoid the situation.
      `--onto <entry>` sets a destination for them explicitly.

### Distribution

- [ ] Process destination entries in **topological order** (parents first); within an entry,
      preserve the original commit order.
- [ ] For each destination `T`: verify `isAncestor(T.base, T)`, then cherry-pick `T`'s group onto
      `T` in the hidden worktree. `T.base` does not change.

### The descendant problem, and how it is actually solved

The dangerous case: the agent is on `auth-tests` and tags a commit `Stack-Entry: auth-refactor`
— its *parent*. That commit is already in `auth-tests`'s history. After it is cherry-picked onto
the parent and `auth-tests` is restacked, the same change is in flight twice.

Relying on `git rebase`'s patch-id dedup to drop the copy is not good enough: it only works when
the cherry-pick onto the parent produced a byte-identical patch, which stops being true the moment
that cherry-pick needed conflict resolution.

- [ ] **Entries touched by absorb are rebuilt by explicit cherry-pick, not by `rebase --onto`.**
      Rebuild `E` on its parent's new tip from the trailer-filtered list of commits that belong to
      `E`. Foreign commits are dropped by construction, deterministically, with no patch-id
      reliance. Untouched descendants further down are restacked normally (§1.6).
- [ ] **Postcondition, verified and cheap:** for every entry `T`, every trailer-bearing commit in
      `T.base..T` must name `T`. We stamp the trailers, so this is an exact check, not a heuristic.
      Failure stops the operation and prints the `undo` command.
- [ ] Finally reset `W` to the rebuilt tip of `E` (or, when `W` is not an entry, to the configured
      landing ref), and restore the user's checkout.

### Resumability

- [ ] A conflicted cherry-pick stops, persists `.git/prstack/absorb-state.json` (plan, position,
      completed groups), and exposes `continue` / `abort` mirroring git's verbs.
- [ ] `abort` restores the undo snapshot — including `W` — and leaves no partial distribution.

## 1.8 Operations API (`core/src/ops/`)

The verbs the CLI and desktop app both call. Each takes a context, returns a structured result,
and snapshots first.

- [ ] **Every op takes `ctx = { repo, signal?: AbortSignal, onProgress?: (e: ProgressEvent) => void }`.**
      Phase 4 requires streaming progress and cancellation; retrofitting an `AbortSignal` through a
      shell-out layer afterwards is genuinely painful, and the desktop app is the only consumer
      that cannot work without it.
- [ ] `ProgressEvent` is a typed union (`step-start`, `step-done`, `conflict`, `note`) with a
      stable shape — the CLI renders it to stderr, the app renders it to the UI.
- [ ] `initRepo({ trunk })`, `createStack`, `newEntry`
- [ ] `deleteEntry(entry, { children })` — children policy is explicit: `reparent` (to the
      grandparent, the default), `cascade` (delete the subtree), or refuse when the entry has
      children and no policy was given.
- [ ] `move(entry, newParent)` — reparent + restack descendants
- [ ] `reorder(a, b)` — computes the **final** tree, validates it once, snapshots once, restacks
      once. Not "two `move`s": that publishes an intermediate state, restacks twice, and takes two
      undo steps to reverse one user action.
- [ ] `split(entry, ...)` / `squash(entries)` — entry surgery. Listed here because the Phase-3 CLI
      exposes them and forbids stack logic in `packages/cli`; without an op they have nowhere to
      live.
- [ ] `absorb(...)` — see §1.7
- [ ] `whose(paths)` — returns, **per path, a ranked list** of candidate entries with a reason
      (commit count touching it, topological depth). Not a `Map<path, entry>`: two entries touching
      one file is normal, there is no global ordering across sibling branches, and a map encodes a
      uniqueness that does not exist.
- [ ] `doctor()` — drift detection: branch tip ≠ recorded, recorded base not an ancestor of the
      branch, entry branch missing, orphaned metadata, cycles, stale lock, stale hidden worktree,
      git below the version floor, a `refs/heads/prstack` branch blocking `refs/heads/prstack/meta`,
      unpushed pending mutations.
- [ ] `undo()`
- [ ] **Performance budget:** the read path behind `status` completes in <200 ms warm on a
      10-entry stack. An agent calls it in a loop; assert it in a test so it stays true.

## 1.9 Tests

- [ ] Unit: tree utils, slug encoding round-trip, schema versioning, trailer parsing, stack-id
      determinism, ref-name validation (including a branch literally named `--force`).
- [ ] Integration on real temp repos:
  - linear stack of 3: edit the bottom, restack, assert all tips and recorded bases.
  - **tree case**: one parent, two children; restack touches both, in order.
  - restack leaves the user's original branch checked out and the working tree untouched.
  - `isAncestor` precondition: corrupt a recorded base, assert restack refuses instead of
    replaying the wrong range.
  - conflict mid-restack → `continue` resumes → final state correct.
  - conflict mid-restack → `abort` → refs byte-identical to the pre-op snapshot.
  - undo snapshot with a `a/b` + `a/b/c` branch pair (D/F conflict regression).
  - **absorb, the descendant case**: on a child branch, commit tagged for the parent; assert the
    change lands once, on the parent, and the postcondition check passes.
  - absorb with a conflicting cherry-pick → `continue` and `abort` paths.
  - absorb with untagged commits → default policy errors and reports, `--onto` places them.
  - CAS: two clones mutate different entries of one stack concurrently → both land, no loss.
  - CAS: two clones mutate the **same** entry → second retries and applies on top of the first.
    Driven through the `hooks.beforePush` seam so the interleaving is real and deterministic.
  - offline: mutate with no remote, reconnect, assert the replay log lands every change in order.
  - lock: a second process refuses to start a restack and names the holder.
  - `doctor` detects each drift class it claims to.

## Done when

Stacks can be created, reparented, reordered, absorbed into, and restacked entirely offline;
tree cases, the absorb-onto-ancestor case, and conflict-resume are covered; concurrent metadata
writes from two clones converge without loss; and no operation leaves the user's working tree or
checked-out branch changed.
