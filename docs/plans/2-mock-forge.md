# Phase 2 — Mock forge provider + submit/sync

**Goal:** the forge boundary exists, one deterministic fake implements it, and the full PR
lifecycle (submit → merge → sync → resubmit) runs green against that fake.

Prereqs: [Phase 1](./1-core-library.md). Design reference:
[`stacking-system-design.md`](../stacking-system-design.md) §4, §7.
Review that shaped this plan:
[`2026-08-15-plan-pressure-test.md`](../research/2026-08-15-plan-pressure-test.md).

## 2.1 Provider interface (`core/src/forge/`)

```ts
interface ForgeProvider {
  readonly capabilities: ForgeCapabilities
  resolvePR(branch: string): Promise<PRRef | null>
  getParent(pr: PRRef): Promise<string>
  setParent(pr: PRRef, branch: string): Promise<void>
  createPR(o: CreatePROptions): Promise<PRRef>
  getState(pr: PRRef): Promise<{ state: 'open'|'merged'|'closed'; mergedIntoSha?: string }>
  listPRs(filter: PRFilter): Promise<PRRef[]>
  comment(pr: PRRef, body: string): Promise<CommentRef>
  listComments(pr: PRRef): Promise<CommentRef[]>
  updateComment(c: CommentRef, body: string): Promise<void>
  updateBody(pr: PRRef, body: string): Promise<void>
}

interface ForgeCapabilities {
  canRetarget: boolean
  supportsDraft: boolean
  supportsAutoMerge: boolean
  closesPRWhenBaseDeleted: boolean
  maxBodyLength: number
  maxCommentLength: number
}
```

- [ ] `listComments` exists so the stack comment can be **recovered** when the local cache is
      gone — see §2.3 step 5. Without it, a fresh clone cannot find the comment it wrote and
      every submit appends a new one.
- [ ] `maxCommentLength` is separate from `maxBodyLength`; the real forges cap them differently.
- [ ] Everything async; every method may throw a typed `ForgeError`
      (`AuthError`, `RateLimitError`, `NotFoundError`, `UnsupportedError`, `TransientError`).
- [ ] The core **must not branch on provider name** — only on capability flags. Enforce with a
      lint rule or a review checklist item; this is the whole point of the abstraction.
- [ ] Provider registry + resolution from config / `PRSTACK_FORGE` env / `origin` remote URL.
- [ ] **State mapping is explicit:** forge `closed` (not merged) maps to entry state `closed`, not
      to `abandoned`. `abandoned` means the user dropped the entry; they are different situations
      and `sync` must not conflate them.

## 2.2 Mock provider (`core/src/forge/mock/`)

- [ ] JSON-file backed (path from `PRSTACK_MOCK_STATE`), so state survives across CLI
      invocations in tests and can be inspected after a failure.
- [ ] Deterministic: sequential PR numbers, no clocks, no randomness.
- [ ] **Backed by a real bare repo — required, not optional.** Pushes are genuine pushes and
      merges produce genuine merge/squash commits. If these are simulated, the `sync` tests prove
      nothing about the subtlest correctness claim in the whole design (that the recorded `base`
      drops exactly the parent's commits after the parent lands on trunk).
- [ ] Merge strategy is configurable per mock repo — `squash`, `rebase`, `merge-commit` — and the
      lifecycle tests run against all three. The recorded-base mechanism is strategy-agnostic and
      the tests should demonstrate that rather than assume squash.
- [ ] Models the real hazards, not a happy path:
  - deleting a base branch closes dependent PRs when `closesPRWhenBaseDeleted` is set
  - `setParent` throws `UnsupportedError` when `canRetarget: false`
  - body and comment truncation at the respective caps
- [ ] **Failure injection** driven by the state file: rules matching
      `{ method, matchArg, failWith, times, after }`. `after: 'effect'` fails **after** the state
      mutation has been applied — that is the crash window that actually matters (§2.5).
- [ ] Capability presets emulating each real target (`github`, `gitlab`, `gitea-no-retarget`) so
      Phase-2 tests already cover the degraded paths the deferred providers will hit.

## 2.3 `submit` (`core/src/ops/submit.ts`)

1. [ ] Restack first; refuse if out of date (`--no-restack` escape hatch).
2. [ ] Push branches **bottom-up** with `--force-with-lease --force-if-includes`. Lease failure
       surfaces, never clobbers.
       **First push of a new branch:** there is no remote-tracking ref, and a bare
       `--force-with-lease=<ref>` errors in that state. Use the empty-expectation form
       `--force-with-lease=<ref>:` — "this ref must not exist yet". Obscure enough to be worth
       writing down.
3. [ ] For each entry without a recorded PR: **`resolvePR(branch)` first, and only `createPR` if
       it returns null.** The dangerous crash is not a failing `createPR` — it is a *succeeding*
       one whose PR number never reaches metadata, after which a rerun opens a duplicate PR.
       Resolve-then-create closes that window; if `resolvePR` finds a PR metadata does not know
       about, adopt it rather than creating a rival. Record `pr` + `state` in metadata (one CAS
       write per entry).
4. [ ] For each entry with a PR whose base ≠ metadata parent: `setParent`. If `canRetarget` is
       false, surface a clear instruction rather than silently closing and recreating.
       **Document the real cost:** with `canRetarget: false`, the ordinary lifecycle (parent
       merges → children must move to trunk) is blocked *every time*, and the user must retarget
       by hand in the web UI. That is an accepted, documented limitation of such forges, not an
       edge case, and `submit`/`sync` should say so plainly when they hit it.
5. [ ] Regenerate the stack comment (a checkbox tree marking "you are here") on every PR. One
       comment per PR, updated in place. **Identified two ways**, because either alone fails:
       a `commentRef` persisted on the entry, *and* a stable marker
       `<!-- prstack:stack-comment:<stack-id> -->` in the body, recovered via `listComments` when
       the ref is missing (fresh clone, dropped cache, comment written by a collaborator).
6. [ ] Flags: `--draft`, `--all`, `<entry>...`, `--dry-run` (prints the plan, touches nothing).
7. [ ] Merge-queue detection → warn at submit (capability-driven).

## 2.4 `sync` (`core/src/ops/sync.ts`)

1. [ ] Fetch trunk; `getState` for every entry with a PR.
2. [ ] For each merged entry, **in this order**: mark merged → retarget its children to its
       parent → `rebase --onto trunk <child.base>` each child → only then consider branch
       deletion. Ordering is load-bearing on GitHub.
3. [ ] Once a parent lands on trunk, the child still carries copies of the parent's commits under
       different SHAs — true for squash merges, rebase merges, and merge commits alike. The
       **recorded `base`** is what drops exactly those, independent of merge strategy. Expect
       "already applied" / empty commits and handle them.
4. [ ] Use `mergedIntoSha` to verify the merge is actually reachable from the fetched trunk before
       pruning or deleting anything. It is otherwise dead weight in the interface, and it is the
       one cheap guard against acting on a stale or lying forge response.
5. [ ] Prune fully-merged entries; delete remote branches only if we created them and only after
       retargeting is confirmed.
6. [ ] An entry whose PR came back `closed` (not merged) is marked `closed` and left in the tree
       for the user to decide on. Never auto-prune it — a closed PR is frequently reopened.
7. [ ] `--dry-run` and `--json`.

## 2.5 `adopt` (`core/src/ops/adopt.ts`)

Listed in the Phase-3 CLI surface with no implementing op anywhere; it belongs here because it
reads the forge. It is also the migration path for anyone who already has stacked PRs.

- [ ] `adopt(prs)` — for each PR: `getParent` to learn its base, create an entry with
      `parent = base` (or trunk if the base is not itself adopted), and set `base` to the current
      merge-base of the branch and its parent, since we have no recorded history for it.
- [ ] Validate the resulting shape with `validateTree`; a set of PRs whose bases form a cycle or
      reference unknown branches is rejected with an explanation, not silently flattened.
- [ ] `--dry-run` shows the tree that would be created.
- [ ] Adopted entries are flagged `adopted: true` for one restack, since their `base` is inferred
      rather than recorded and is therefore the one place a merge-base is trusted.

## 2.6 Tests

- [ ] Full lifecycle, linear: build 3 entries → submit → merge bottom → sync → resubmit. Assert
      PR bases at every step. Run against all three mock merge strategies.
- [ ] Full lifecycle, **tree**: two children of one parent; merge the parent; both children
      retarget to trunk and rebase correctly.
- [ ] `canRetarget: false` preset → submit produces an actionable error, no partial mutation.
- [ ] `closesPRWhenBaseDeleted` preset → sync never deletes a branch before retargeting.
- [ ] **Duplicate-PR regression:** inject `createPR` failure with `after: 'effect'` — the mock
      records the PR, *then* throws. Rerunning submit must find the existing PR via `resolvePR`
      and create nothing. (Failing `createPR` outright is the easy path and proves much less.)
- [ ] Stack comment: updated not duplicated across repeated submits; and recovered via the marker
      after the local cache and `commentRef` are deleted.
- [ ] Body/comment truncation does not corrupt the machine-readable block.
- [ ] First push of a brand-new branch succeeds under the empty-lease form.
- [ ] `adopt` on a hand-built set of PRs reconstructs the right tree; a cyclic set is rejected.
- [ ] Closed-not-merged PR is marked `closed` and survives a `sync` without being pruned.

## Done when

A full stack lifecycle — build, submit, merge the bottom entry, sync, resubmit — runs green
against the mock for both linear and tree stacks, across all three merge strategies, including the
degraded-capability presets, and a crash between "forge created the PR" and "metadata recorded it"
does not produce a duplicate PR.
