# Pressure test — initial plans (Phases 0–4)

**Status: resolved.** All findings below were folded into the plans on 2026-08-15, along with
`stacking-system-design.md` (§3, §5, §6, §10, §11) and `debugging.md`. This document is kept as
the rationale record — the plans state *what* to build, this states *why* several of the choices
are counterintuitive. Section numbers in the findings refer to the **pre-revision** plans; the
resolution table at the end gives current locations.

Date: 2026-08-15
Subject: [`docs/plans/initial-tasklist.md`](../plans/initial-tasklist.md) and plans `0-toolchain`
through `4-desktop-app`, checked against [`stacking-system-design.md`](../stacking-system-design.md).

Method: read every plan as if implementing it, looking for (a) steps that cannot be executed as
written, (b) claims that are false about git or the forges, (c) cross-phase dependencies that no
phase builds, (d) acceptance criteria that would pass while the product is broken.

Findings are ordered by severity. Each names the file it lands in.

---

## Critical — would produce wrong behavior or wasted implementation

### C1. `absorb` is one bullet and it is the whole agent workflow

`1-core-library.md` §1.6 specifies absorb as: *"group commits ahead of base by `Stack-Entry:`
trailer, cherry-pick each group onto its branch, restack, reset the working branch."* That is a
summary, not an algorithm, and the interesting cases are all unaddressed:

- **The agent is sitting on a descendant.** Agent is on `auth-tests`, commits with
  `Stack-Entry: auth-refactor` (its *parent*). The commit is now in `auth-tests`'s history. After
  it is cherry-picked onto `auth-refactor` and `auth-tests` is restacked, the same change is
  applied twice unless the rebase drops it by patch-id — which only happens if the cherry-pick
  produced a byte-identical patch. It usually will; when it doesn't, the user gets a conflict
  against their own change with no explanation.
- **Which branch is "the working branch"?** If the agent is on a branch that is not a stack entry
  at all (common — it's on whatever it started on), "reset the working branch" is undefined.
- **What is "ahead of base"?** Ahead of *which* entry's base, when HEAD may not be an entry?
- Trailer naming an entry that does not exist; multiple trailers on one commit; merge commits in
  the range; commits already present on the target branch.

Absorb deserves its own numbered section with a stated algorithm and a decision table for the
above. Without it, this is the single most likely source of data loss in v1.

**Lands in:** `1-core-library.md` §1.6 → promote to its own §1.7.

### C2. Restack and absorb check out branches — which is exactly what Mode B promised to avoid

`git rebase --onto X <base> C` checks out `C`. A restack of a 5-entry stack checks out five
branches and leaves HEAD on the last one. `cherry-pick` in absorb does the same. So the pitch —
"the agent never checks out a branch" (`3-cli.md` Done-when) — is true of the *agent* and false of
the *tool*: the working tree churns underneath the agent mid-session, files change on disk, and
HEAD ends up somewhere the agent did not put it. That is the precise failure Mode B exists to
prevent.

Two consequences the plans do not state:

1. Restack must restore the original HEAD/branch on **success**, not just on abort. Only the undo
   path currently mentions restoring the pre-op checkout (`1-core-library.md` §1.4).
2. The "no worktrees in v1" decision is now load-bearing in a way it was not when it was made.

**Recommendation:** the cheap fix is not per-entry worktrees (correctly deferred) but **one
reusable hidden worktree** at `.git/prstack/worktree`, created lazily, used for every rebase and
cherry-pick. Cost is one extra checkout of the repo on disk; benefit is that restack, absorb, and
submit never touch the user's or the agent's working tree, and the dirty-worktree refusal in §1.5
stops being a constant obstruction. This should be decided now, because it changes the signature
of every git wrapper (they all need a `cwd`).

**Lands in:** `1-core-library.md` §1.1, §1.5, §1.6; note in `initial-tasklist.md` decisions.

### C3. The metadata CAS loop should not use `--force-with-lease` at all

`1-core-library.md` §1.3 specifies
`push --force-with-lease=refs/heads/prstack/meta:<observed>`. But the meta branch is
**append-only** — every mutation builds a commit on top of the observed tip. A plain
`git push origin prstack/meta` already rejects non-fast-forwards, and that rejection *is* the
compare-and-swap. Using a force variant buys nothing and adds a failure mode: any bug that
computes the wrong parent silently discards another user's commits instead of being rejected.

Also, plain `--force-with-lease=<ref>` (no expected value) is unsafe in the presence of background
fetches — the lease is checked against the remote-tracking ref, which a `git fetch` from any other
process may have already advanced. Git added `--force-if-includes` (2.30) for exactly this. Where
force-push *is* required — the stack branches, in restack and submit — the plans should pair
`--force-with-lease` with `--force-if-includes`.

**Additionally:** the first push of a stack branch has no remote-tracking ref, and
`--force-with-lease=<ref>` errors in that state. The correct form for "must not exist yet" is
`--force-with-lease=<ref>:` with an empty expected value. This is obscure enough to be worth
writing into the plan.

**Lands in:** `1-core-library.md` §1.3; `2-mock-forge.md` §2.3 step 2; `stacking-system-design.md` §3.

### C4. `submit` can create duplicate PRs; the test that claims to cover this doesn't

`2-mock-forge.md` §2.3 step 3 says *"for each entry without a PR: `createPR(...)`. Record `pr` in
metadata (one CAS write per entry, so a crash mid-submit does not lose PR numbers)."* The
per-entry write narrows the window but does not close it: the dangerous crash is **after the forge
creates the PR and before the CAS write lands**. Rerunning submit then creates a second PR for the
same branch.

The interface already has the fix — `resolvePR(branch)` — and submit never calls it. Step 3 must be
*resolve, then create only if absent*, and should also reconcile: if `resolvePR` finds a PR that
metadata doesn't know about, adopt it rather than creating a rival.

The Phase-2 test injects a failure *in* `createPR`, which exercises the easy path. The test that
matters injects a **post-success crash** (mock records the PR, then throws), then asserts a rerun
produces no duplicate.

**Lands in:** `2-mock-forge.md` §2.3 step 3 and §2.5.

### C5. Undo snapshot refs will hit directory/file conflicts on real branch names

`1-core-library.md` §1.4 snapshots to `refs/prstack/undo/<seq>/<name>` with `<name>` the branch
name. Given the very ordinary pair of branches `joe/auth` and `joe/auth/tests`, this asks git for
both `refs/prstack/undo/7/joe/auth` and `refs/prstack/undo/7/joe/auth/tests` — a D/F conflict.
`update-ref` refuses, and undo silently stops covering part of the stack, or the whole operation
aborts *before* the risky part.

Snapshot names must be encoded (the same slug encoding used for metadata filenames), with the true
branch name recorded in a manifest blob alongside. Test it explicitly with a `a/b` + `a/b/c` pair.

**Lands in:** `1-core-library.md` §1.4.

### C6. Restack does not verify its own precondition

The primitive `git rebase --onto <new tip of X> <C.base> C` is only correct if `C.base` is an
ancestor of `C`. If it is not — someone rebased outside the tool, an earlier restack half-completed,
an undo restored branches but not metadata — the rebase silently replays *the wrong commit range*.
There is no error; you just get a branch with commits that don't belong to it or missing commits
that do.

`isAncestor` is already in the §1.1 wrapper list. §1.5 must require `isAncestor(C.base, C)` before
each step and refuse with a pointer to `doctor` when it fails. This is a two-line check that
prevents the worst silent corruption in the design.

**Lands in:** `1-core-library.md` §1.5.

---

## Significant — gaps that will stall a phase or force rework

### S1. Three CLI commands have no implementing operation in any prior phase

`3-cli.md` §3.2 lists `adopt <pr>...`, `split <entry>`, and `squash <entry>...`. The Phase 1 ops
API (§1.6) lists `initRepo, createStack, newEntry, deleteEntry, move, reorder, absorb, whose,
doctor, undo`. Phase 2 adds `submit` and `sync`. Nothing implements adopt, split, or squash — and
`3-cli.md` states, correctly, that there is to be **no stack logic in `packages/cli`**.

`adopt` is also a Phase-2 concern (it reads the forge), while split/squash are Phase-1 history
surgery. Either add them to §1.6/§2.x or cut them from the Phase-3 surface. Adopt is the one worth
keeping — it's the migration path for anyone with existing PRs.

### S2. Phase 4 requires progress streaming and cancellation that Phase 1 does not build

`4-desktop-app.md` §4.1: *"Long operations stream progress events back to the UI; the window must
never block on a rebase."* The Phase 1 ops API is specified as *"takes a context, returns a
structured result"* — no event emission, no `AbortSignal`. Retrofitting cancellation through a
shell-out layer is genuinely painful (child-process kill semantics differ on Windows, and killing
mid-rebase leaves git state to clean up).

Add to §1.6 now: every op takes `{ signal?: AbortSignal, onProgress?: (e: ProgressEvent) => void }`
in its context, and every long-running op checks the signal between steps (never mid-rebase — at
step boundaries, where `.git/prstack/restack-state.json` is consistent).

### S3. `pathOwners` in `status --json` contradicts "make `status` cheap"

`3-cli.md` §3.2 says status is *"the single most important command for an agent; make it cheap
(cache-backed, no network)"*, and §3.3 says status includes a `pathOwners` map. Computing path
ownership requires diffing every entry against its base — for a 6-entry stack that is six diffs on
every status call, in the hot loop of an agent.

Compounding this: **`whose(path)` as specified is ill-defined.** "Which entry last touched a path"
has no meaning across sibling branches (there is no global ordering), and two entries touching the
same file is normal, not exceptional. A `Map<path, entry>` encodes a false uniqueness.

Recommendation: `whose` returns a ranked `entry[]` per path with the reason (touched in N commits /
most recent by topo depth). `status` omits `pathOwners` by default and gains `--paths <p>...` to
compute it on demand; state a warm-cache budget for plain `status` (suggest &lt;200 ms) and test it.

### S4. Offline mode plus CAS is unspecified, and Phase 1's acceptance criterion depends on it

`1-core-library.md` §1.3 has one bullet: *"if no remote is configured or the fetch fails, operate on
the local ref and mark the store dirty for a later push."* Phase 1's Done-when is *"stacks can be
created, reparented, reordered, and restacked entirely offline."*

The hard part is reconnection. After N offline mutations you hold N local commits built on a stale
tip. The remote has moved. The CAS loop as described replays *one* mutation onto fresh state — it
has no story for replaying a queue. And the meta branch's per-entry file sharding means the merge
is usually trivial, but "usually" needs a mechanism.

Pick one and write it down:
- **(a) Replay log** — record mutations (not trees) in `.git/prstack/pending.jsonl`; on reconnect,
  fetch and replay each in order through the normal CAS path. Local meta commits are provisional.
- **(b) Three-way merge** — treat it as a genuine merge of the meta branch with a
  union/per-file-wins driver. More powerful, much more to get wrong.
- **(c) Offline = read-only for shared stacks**, writes allowed only when the meta ref is
  fetchable. Weakest, but honest and small.

(a) is the recommendation; it also gives the audit log a clean story.

### S5. Nothing prevents two `prstack` processes racing in one repo

`4-desktop-app.md` §4.3 explicitly states *"the CLI and the app will be used in the same repo
simultaneously"*. Git's `index.lock` serializes some of it, but nothing protects
`.git/prstack/restack-state.json`, the undo sequence counter, or an in-progress rebase from a
second process starting one. Two concurrent restacks in one worktree will corrupt each other.

Needs a repo-scoped advisory lock file (`.git/prstack/lock` with pid + operation + start time,
stale-lock detection, a clear "operation X is in progress, started by pid N" error). Small, and
much cheaper to add now than after four call sites exist.

### S6. Repo-level config has no home, which undercuts the multi-user goal

`3-cli.md` has `init [--trunk main] [--forge mock]` and `2-mock-forge.md` §2.1 has *"provider
resolution from config"*, but no plan says where config lives. This matters: if trunk and forge
settings live in `.git/prstack/config.json`, they are per-clone, every collaborator must run `init`
independently, and two users can disagree about the trunk of a shared stack — with the metadata
happily recording entries whose parent is a branch the other user doesn't consider trunk.

Recommendation: shared defaults in a `config.json` **on the meta branch** (trunk, forge kind,
default policies), per-clone overrides in `.git/prstack/config.json`, env last. Also decide whether
trunk is repo-wide or per-stack — §2 of the design doc says repo-wide, but `stack.json` is listed
as containing `trunk`. That is a real contradiction between the design doc and the Phase-1 layout.

### S7. Stack ids and branch slugs are underspecified in ways that bite

- **Stack id generation is unspecified.** It must be unique across users creating stacks offline
  and stable enough to be a directory name. Suggest slug-of-name plus a short content hash, with a
  documented collision rule.
- **Percent-encoding does not solve case-insensitivity**, which §1.3 claims it does: `Feature` and
  `feature` both percent-encode to themselves. The saving grace is that these paths live in git
  *trees* and are never checked out — so the filesystem never sees them. That makes the claim
  harmless but wrong, and it becomes a live bug the moment the `.git/prstack/` cache writes those
  slugs as real filenames. Fix the reasoning and make the cache hash its keys.

### S8. The stack comment cannot be found again

`2-mock-forge.md` §2.3 step 5: *"one comment per PR, updated in place via `updateComment` — do not
spam new comments."* Two problems: the provider interface has no `listComments`, and nothing says
the `CommentRef` is persisted to metadata. On a fresh clone, or after the local cache is dropped,
there is no way to locate the existing comment and every submit appends a new one.

Fix: persist `commentRef` on the entry **and** embed a stable marker
(`<!-- prstack:stack-comment:<stack-id> -->`) so a second mechanism can recover it; add
`listComments(pr)` to the interface. Also note `maxBodyLength` is a *body* limit — comments have
their own, usually different, cap.

### S9. `reorder` as "two `move`s" is non-atomic and restacks twice

`1-core-library.md` §1.6. The sequence does work (reparent the child to the grandparent first, then
the parent to the child — no intermediate cycle), but each `move` triggers a full restack of
descendants and its own metadata write. A failure between them leaves a published half-swap, and
undo takes two steps to reverse one user action.

Reorder should compute the **final** tree, validate it once, snapshot once, restack once.

### S10. Mock provider backed by a real bare repo: "optional but preferred" should be "required"

`2-mock-forge.md` §2.2. If pushes and squash-merges are simulated, the `sync` tests — the ones
covering the subtlest correctness claim in the whole design (recorded base drops exactly the
parent's commits after a squash) — prove nothing about git's actual behavior. Make the real bare
repo mandatory for the lifecycle tests.

Related: §2.4 step 3 says *"because trunk merges are squashes…"*. The mechanism does not actually
depend on squash — recorded `base` is correct for merge commits and rebase-merges too. Saying
"squash" builds in a false dependency and will send someone hunting for a bug the first time a user
has merge commits enabled.

### S11. Test environment hygiene is close but has holes that cause hangs, not failures

`0-toolchain.md` §0.5 clears `GIT_DIR`, `GIT_WORK_TREE`, `GIT_CONFIG_*` and sets a null global
config. Still missing:

- `GIT_CONFIG_NOSYSTEM=1` — the system gitconfig is separate from the global one.
- `GIT_TERMINAL_PROMPT=0`, `GIT_ASKPASS=true`, `SSH_ASKPASS=true`, `GIT_SSH_COMMAND` with
  `BatchMode=yes` — without these a test that touches an unexpected remote **hangs in CI** rather
  than failing. On Windows it can pop a credential dialog.
- Override `HOME` *and* `USERPROFILE` (git for Windows reads `.gitconfig` via both).
- `init.templateDir` / `core.hooksPath` — a developer with global hooks gets them copied into every
  `git init` fixture.
- Prefer an empty temp file over `/dev/null` for `GIT_CONFIG_GLOBAL`; it behaves identically on both
  platforms with no special-casing.
- Set `core.autocrlf=false`, `core.safecrlf=false`, `core.longpaths=true` locally in fixtures.

### S12. No minimum git version is stated anywhere, and one modern feature is unconsidered

The plans assume `git init -b` (2.28), `GIT_CONFIG_GLOBAL` (2.32), and recommend
`--force-if-includes` (2.30). Declare a floor — **2.34** is a reasonable, widely-available line —
check it in `doctor`, and check it in the testkit so a stale git produces a clear message rather
than a bizarre parse failure.

Separately: **`git rebase --update-refs` (2.38) is not mentioned in any plan.** It rebases
intermediate branch refs in one pass, which is most of a linear restack. It does *not* handle trees
and does not update recorded bases, so it probably isn't the right primitive — but the plan should
say so explicitly rather than leave a reviewer wondering whether it was considered.

---

## Minor — worth fixing, cheap

- **M1. Ref/branch names are never validated.** A branch name beginning with `-` is still parsed as
  an option by git even when arguments are passed as an array. Validate with
  `git check-ref-format --branch` on ingest and use `--` separators in wrappers. (`1-core-library.md`
  §1.1)
- **M2. The CAS loop has no test seam.** The Phase-1 tests claim to verify "two clones mutate the
  same entry → second retries and applies on top", but without an injectable hook between fetch and
  push the test can only run the two writers sequentially, which proves nothing. Add an internal
  `beforePush` hook the testkit can await on. (`1-core-library.md` §1.7)
- **M3. Meta writes during restack are unbatched.** Restacking a 6-entry stack as specified is six
  metadata commits and potentially six pushes. Decide: advance the *local* meta ref per step (so a
  crash is recoverable) and push once at the end.
- **M4. `deleteEntry` says nothing about children.** Reparent to grandparent, refuse, or cascade —
  pick one.
- **M5. Entry state has no `closed`.** `getState` returns `open | merged | closed`; `EntryState` is
  `draft | open | merged | abandoned`. A PR closed-without-merge on the forge has no mapping. Either
  add `closed` or document that it maps to `abandoned`.
- **M6. `mergedIntoSha` is returned by `getState` and never used.** Either use it to verify the
  merge before pruning, or drop it from the interface.
- **M7. `canRetarget: false` is a bigger limitation than the plan admits.** If a provider can't
  retarget, the normal lifecycle (parent merges → children must move to trunk) is blocked every
  time. `2-mock-forge.md` should state that as an accepted, documented limitation with the manual
  workaround, not just "surface a clear instruction".
- **M8. D/F conflict on the meta ref itself.** A branch literally named `prstack` makes
  `refs/heads/prstack/meta` uncreatable. `doctor` should detect and explain it.
- **M9. tsgo declaration emit.** `0-toolchain.md` §0.4 says ".d.ts via tsgo or `tsc
  --emitDeclarationOnly`". Declaration emit and project references have been the last things to
  land in `@typescript/native-preview`; plan for `tsc` as the emit path (so `typescript` stays a
  devDependency) and treat tsgo-only as an upgrade.
- **M10. nw.js browser-context isolation is asserted, not enforced.** `4-desktop-app.md` §4.1 says
  no git/fs from the browser context — nw.js grants node access to the browser context *by default*.
  Name the manifest settings (`node-remote` scope, `nodejs: false` on the UI window) that actually
  enforce it.
- **M11. Headless nw.js in CI needs `xvfb`.** Say so in §4.4; it is the first thing that fails.
- **M12. Undo refs are per-clone.** Fine — but state it, because "undo" reads as if it could reverse
  another user's operation, and it cannot.
- **M13. No performance budget anywhere.** At minimum give `status` a warm number and assert it.

---

## What holds up

Worth recording, so the revision doesn't churn what's already right:

- **Recorded `base` instead of computed merge-base** is the correct core decision and is threaded
  consistently through restack, sync, and doctor. Most of the hazards above are implementation
  detail *around* this; the invariant itself is sound.
- **Per-entry file sharding on one meta branch** genuinely does remove the conflict pressure, and
  the accompanying decision to keep one ref per repo is right.
- **Capability flags rather than provider-name branching**, with degraded-capability presets tested
  in Phase 2 before any real provider exists, is the right sequencing — it means the deferred
  providers are filling in a proven shape.
- **Subprocess-level CLI tests** (`3-cli.md` §3.5) are the correct call; importing the CLI module
  would miss exactly the argv/exit-code/stream-separation bugs that break an agent.
- **Asserting on-disk refs rather than the DOM** in the Phase-4 e2e is the right acceptance bar.
- **Windows as a first-class CI target from Phase 0** — with this much path and process handling,
  anything less would ship broken.
- Phase boundaries are clean apart from S1 and S2; each phase's Done-when is a real, testable
  statement rather than a vibe.

---

## Resolutions

Applied 2026-08-15. Where a fix went beyond "write down the missing step", the decision is noted.

| # | Resolution | Landed in |
|---|---|---|
| C1 | Absorb given a full algorithm, including a **postcondition check on trailers** and rebuilding touched entries by explicit trailer-filtered cherry-pick — patch-id dedup is not relied on | `1-core-library.md` §1.7 |
| C2 | **One shared hidden worktree** at `.git/prstack/worktree` for all history rewriting; every git wrapper takes a `cwd`; HEAD restored on success as well as abort | `1-core-library.md` §1.2, §1.6; design §5 |
| C3 | Metadata CAS is a **plain push**; `--force-with-lease` + `--force-if-includes` reserved for stack branches; empty-lease form for first pushes | `1-core-library.md` §1.4; `2-mock-forge.md` §2.3; design §3 |
| C4 | `submit` does **resolve-then-create**; the regression test injects a post-effect crash | `2-mock-forge.md` §2.3, §2.6 |
| C5 | Undo snapshot refs use encoded names + a manifest blob; `a/b` + `a/b/c` regression test | `1-core-library.md` §1.5 |
| C6 | `isAncestor(base, branch)` required before every restack step | `1-core-library.md` §1.6; design §6 |
| S1 | `split`/`squash` added to the Phase-1 ops API; `adopt` given its own Phase-2 section; every CLI command now maps to a named op in a table | `1-core-library.md` §1.8, `2-mock-forge.md` §2.5, `3-cli.md` §3.2 |
| S2 | Ops context carries `signal` + `onProgress`; typed `ProgressEvent`; cancellation at step boundaries only | `1-core-library.md` §1.8 |
| S3 | Path ownership is opt-in (`status --paths`), returned as a **ranked list per path**; 200 ms warm budget on `status`, asserted | `1-core-library.md` §1.8, `3-cli.md` §3.3 |
| S4 | Offline writes become a **mutation replay log** (`pending.jsonl`), replayed through the normal CAS path on reconnect | `1-core-library.md` §1.4 |
| S5 | Repo-scoped advisory lock with holder reporting; CLI exit code `8`; the desktop app uses the same lock | `1-core-library.md` §1.2, `3-cli.md` §3.1, `4-desktop-app.md` §4.3 |
| S6 | Three-layer config; shared `config.json` on the meta branch; trunk is repo-default with a per-stack override, resolving the design-doc contradiction | `1-core-library.md` §1.2; design §3 |
| S7 | Deterministic stack ids from a content hash; the case-insensitivity reasoning corrected and the cache required to hash its keys | `1-core-library.md` §1.3, §1.4 |
| S8 | `listComments` added to the interface; stack comment identified by persisted `commentRef` **and** an embedded marker | `2-mock-forge.md` §2.1, §2.3 |
| S9 | `reorder` computes the final tree and restacks once | `1-core-library.md` §1.8 |
| S10 | Real bare repo now **required**; merge strategy made configurable and all three tested; the squash assumption removed | `2-mock-forge.md` §2.2, §2.4 |
| S11 | Full env-hygiene list incl. `GIT_CONFIG_NOSYSTEM`, terminal/askpass suppression, `HOME`+`USERPROFILE`, template dir | `0-toolchain.md` §0.5 |
| S12 | Git floor of **2.34**, checked in `doctor` and the suite; `--update-refs` explicitly considered and declined | `0-toolchain.md` §0.5, `1-core-library.md` §1.1 |
| M1–M13 | All applied in place; the ones with lasting teeth (D/F refs, lease semantics, hanging credential prompts, patch-id dedup) are also recorded in `docs/debugging.md` | various |

Nothing from this review was rejected or deferred.
