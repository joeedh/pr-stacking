# PR Stacking System — High-Level Design

Status: agreed. Stack and open questions resolved — see [`CLAUDE.md`](../CLAUDE.md) for the
toolchain and §11 below for the answered questions. Implementation is planned in
[`docs/plans/initial-tasklist.md`](plans/initial-tasklist.md); those plans are the operative
detail where they go further than this document.

## 1. Goals

- Build and maintain **stacks** (ordered chains of branches, each branch's parent being
  another branch in the stack or trunk) **without requiring PRs to exist**. PR creation is
  an explicit, later, user-driven step.
- Abstract over forge differences (GitHub / GitLab / Gitea) for reading and writing a PR's
  parent (base/target) branch.
- Let an agent (Claude Code) attribute a change to a specific stack entry without
  necessarily checking that branch out.
- Keep stack metadata somewhere shareable, so multiple users and a future GUI can read and
  edit the same stack.
- End state for every PR is a single squashed commit on trunk; intermediate commits are
  disposable bookkeeping.

## 2. Core model

```
trunk (main)
  └── auth-refactor        parent=main      pr=#101
        └── auth-tests     parent=auth-refactor
              └── auth-docs parent=auth-tests  pr=#104
```

Entities:

- **Stack** — a named set of entries plus an ordering. Really a *tree* rooted at trunk, not
  strictly a line: two children can share a parent. The CLI should support the tree case even
  if the common case is linear.
- **Entry** — one branch that will become one PR. Fields:
  - `branch` — local/remote branch name
  - `parent` — parent entry's branch, or trunk
  - `base` — the commit SHA the branch was last rebased onto (see §6; this is what makes
    restacking reliable)
  - `pr` — forge PR identifier, absent until submitted
  - `state` — `draft` (no PR) / `open` / `merged` / `abandoned`
  - `title`, `body` — optional, used when the PR is eventually created
- **Trunk** — the integration branch; per-repo config, not per-stack.

The critical invariant: **`parent` in our metadata is the source of truth; the forge's base
branch is a projection of it.** Sync is one-way (metadata → forge) except during an explicit
`adopt`/`import` of existing PRs.

## 3. Where metadata lives

Candidate stores, with the tradeoffs that matter here:

| Option | Multi-user | Survives clone | Conflict behavior | Notes |
|---|---|---|---|---|
| `.git/` local file | no | no | n/a | fine as a cache only |
| File committed on each branch | yes | yes | terrible — conflicts on every rebase | rejected |
| PR description (HTML comment blob) | yes | yes | forge-specific, requires PRs to exist | violates "stacks before PRs" |
| Commit trailers | yes | yes | none | good *secondary* record, not queryable |
| **Dedicated orphan branch** | yes | yes | manageable if sharded | **recommended** |

### Recommendation: an orphan metadata branch, sharded per entry

A branch — say `refs/heads/prstack/meta` — with no shared history with trunk, containing:

```
config.json                         # repo-wide shared config: default trunk, forge, policies
stacks/<stack-id>/stack.json        # name, trunk override, ordering hints, owner
stacks/<stack-id>/entries/<branch-slug>.json
```

One file per entry is the important part: two people touching different branches of the same
stack produce no textual conflict, and a three-way merge resolves cleanly. Whole-stack fields
live in the small `stack.json`, which is the only real contention point.

Repo-wide settings belong here rather than in `.git/`, because a per-clone-only trunk lets two
collaborators disagree about the trunk of a stack they share. `stack.json` may override the trunk
per stack, for repos with stacks against both `main` and a release branch.

Writes go through a **compare-and-swap loop**: fetch the meta ref, reset the local ref to the
fetched tip, replay the change on top, and push. The push is a **plain `git push`** — the meta
branch is append-only, so git's own non-fast-forward rejection *is* the compare-and-swap. On
rejection, re-fetch, re-apply, retry a bounded number of times. This gives optimistic concurrency
without a lock server, which is what "support multiple users" mostly needs.

Deliberately **not** `--force-with-lease` here: it buys nothing over the default rejection and
turns "we computed the wrong parent commit" from a loud failure into silent destruction of
someone else's work. Force-with-lease — paired with `--force-if-includes`, since a bare lease is
checked against a remote-tracking ref that any background fetch may have advanced — is reserved
for the stack branches, where rewriting history is the point.

Notes:
- Keep the meta branch's working tree out of the way — it is never checked out into the main
  worktree; read/write it via `git cat-file` / `git hash-object` / `mktree` / `commit-tree`,
  or a throwaway worktree. Users should never see it in their checkout.
- Every commit on the meta branch is an audit log for free — useful for the GUI's history view
  and for recovering from a bad restack.
- **Redundancy:** also stamp a `Stack-Id:` / `Stack-Entry:` trailer on commits, and (once a PR
  exists) a machine-readable block in the PR body. If the meta branch is lost or a user is
  working without our tooling, the stack can be reconstructed. Treat these as derived.
- **Local cache** in `.git/prstack/` for speed and for offline operation; it is always
  rebuildable from the meta branch.

## 4. Forge abstraction

Keep it small. The provider interface is only about things git itself cannot do:

```
resolvePR(branch)            -> PRRef | null
getParent(pr)                -> branch name          # base / target_branch
setParent(pr, branch)        -> void                 # retarget
createPR(head, base, title, body, draft) -> PRRef
getState(pr)                 -> open|merged|closed, mergedIntoSha
listPRs(filter)              -> PRRef[]
comment(pr, body) / updateBody(pr, body)             # for the stack table comment
```

Mapping:
- **GitHub** — `base` on the PR object; `PATCH /pulls/{n}` with `base`. Caveat: GitHub
  auto-closes a PR when its base branch is deleted, so retargeting must happen *before* a
  parent branch is cleaned up.
- **GitLab** — `target_branch` on the MR; `PUT /merge_requests/{iid}`. Note MRs are per-project
  IID, not global. GitLab also has native "merge trains" that we should not fight.
- **Gitea / Forgejo** — GitHub-shaped API (`base`), but retargeting support has historically
  been patchy; the provider should be able to declare `canRetarget: false`, in which case the
  fallback is close-and-recreate, or refuse to reorder until the parent merges.

Providers declare a small capability set (`canRetarget`, `supportsDraft`, `supportsAutoMerge`,
`maxBodyLength`) so the core can degrade gracefully rather than special-case by name.

Auth: delegate to existing CLIs (`gh`, `glab`) when present, else a token from env/keyring.
Detection from the `origin` remote URL, overridable in config.

## 5. Attributing agent work to an entry

This is the piece that makes it usable by Claude Code. Two supported modes:

### Mode A — checkout (simple, default for humans)
`prstack checkout <entry>` switches branches and records "current entry". The agent edits and
commits normally. Downside for an agent: switching branches mid-session churns the working
tree, invalidates its mental model of the file state, and is hostile to parallel work.

### Mode B — deferred attribution (recommended for agents)
The agent stays on whatever branch it is on and makes **normal commits with a trailer**:

```
Add token refresh guard

Stack-Entry: auth-refactor
```

Then `prstack absorb` walks the commits ahead of the recorded base, groups them by
`Stack-Entry`, cherry-picks each group onto the right branch, restacks descendants, and resets
the working branch. Commits without a trailer either go to the current entry (configurable) or
are reported for the user to assign.

For this to be safe:
- The tool must be able to tell the agent, cheaply, **which entry owns a given file/change**.
  A `prstack whose <path>` / `prstack status --json` command that reports the current stack,
  entries, and which entry last touched each path is enough for the agent to pick a trailer.
- `absorb` must be atomic-ish: snapshot refs first (a `refs/prstack/undo/<seq>/` set, with
  branch names encoded — see §10), so a failed absorb is one command to reverse.
- Conflicts during absorb are expected. The flow should stop, leave a resumable state file,
  and expose `prstack continue` / `prstack abort` mirroring git's own verbs — an agent already
  knows that vocabulary.

A note that turns out to be load-bearing: `git rebase --onto` and `git cherry-pick` **check out
their target branch**. So restack and absorb would, naively, churn the working tree of exactly the
agent Mode B exists to protect, and leave HEAD somewhere it did not put it. v1 therefore keeps
**one shared hidden worktree** at `.git/prstack/worktree` and performs all history rewriting
there; the user's checkout is untouched and restored on both success and abort.

A **worktree per entry** remains worth prototyping later — it gives Mode A's simplicity for
parallel agents, at the cost of disk and of build artifacts per tree — but the single shared
worktree gets almost all of the benefit for one checkout's worth of disk.

## 6. Restacking

The core operation. When entry X's content changes (amend, new commit, rebase onto new trunk),
every descendant must be replayed.

For each child C of X, in topological order:
```
git rebase --onto <new tip of X> <C.base> C
C.base = new tip of X
```
Storing `base` explicitly — rather than inferring the merge-base — is what makes this correct
after the parent has been squash-merged or force-pushed, since merge-base is unreliable once
history is rewritten.

Requirements:
- **Verify `C.base` is an ancestor of `C` before every step.** If it is not — drift, a
  half-completed earlier restack, an undo that restored refs but not metadata — `rebase --onto`
  silently replays the *wrong commit range*, with no error. This is the cheapest guard against the
  worst silent corruption in the design.
- Topological traversal, stop at the first conflict, persist progress so `continue` resumes
  rather than restarting.
- Never touch entries whose PR is already merged.
- After a successful restack, one `git push --force-with-lease --force-if-includes` per changed
  branch. Lease failure means someone else moved it → surface, don't clobber.

## 7. Submission and lifecycle

`prstack submit [--all | <entry> ...]`:
1. Restack first; refuse to submit a stack that is out of date.
2. Push branches bottom-up.
3. For each entry without a PR, `createPR(head=entry, base=parent)`. Bottom-up ordering matters:
   the base branch must exist on the remote first.
4. For each entry with a PR whose base ≠ metadata parent, `setParent`.
5. Update each PR body / a single comment with the stack table (checkbox list of the stack,
   marking "you are here"). Regenerate on every submit.

`prstack sync` (run after merges):
1. Fetch trunk; query PR state for every entry.
2. For each merged entry: mark merged, **retarget its children onto its parent** (usually trunk)
   *before* deleting anything, then `rebase --onto trunk <entry.base>` each child. Because trunk
   merges are squashes, the child's copies of the parent's commits are not ancestors of trunk —
   the recorded `base` is what lets us drop exactly those commits. Expect the occasional empty
   commit / "already applied" and handle it rather than erroring.
3. Prune fully-merged entries out of the stack; delete remote branches only if we created them
   and only after retargeting is confirmed.

## 8. CLI surface (sketch)

```
prstack init                       # config trunk, forge, create meta branch
prstack new <name> [--parent X]    # create branch + entry (no PR)
prstack list / log                 # tree view, PR + sync status
prstack status --json              # machine-readable, for Claude Code
prstack checkout <entry>
prstack absorb [--dry-run]         # distribute trailer-tagged commits
prstack move <entry> --parent Y    # reparent, restack
prstack reorder <a> <b>            # swap adjacent entries
prstack split / squash             # entry surgery
prstack restack [--continue|--abort]
prstack submit [--draft] [--all]
prstack sync
prstack adopt <pr>...              # import existing PRs into a stack
prstack undo                       # restore last ref snapshot
```

Every command gets `--json`. That, plus stable exit codes, is what makes this a good agent tool.

## 9. Viewer / GUI app

Because the metadata is a branch, a viewer needs no local clone: it can read
`stacks/**` from `prstack/meta` via the forge's contents API, join against PR state, and render
the tree. Writes from the GUI use the same CAS loop against the same ref, so CLI and GUI are
peers rather than the GUI being a second source of truth.

Suggested split: a small core library (model + git ops + forge providers) consumed by both the
CLI and the app, so there is exactly one implementation of restack/submit semantics.

## 10. Known hazards

- **Force-push races** — mitigated by `--force-with-lease --force-if-includes` on every stack
  branch, by never auto-resolving a lease failure, and by never force-pushing the meta branch at
  all (§3).
- **Stale metadata vs. reality** — someone rebases outside the tool. Need a `prstack doctor`
  that detects drift (branch tip ≠ recorded, base no longer an ancestor) and offers repair.
- **Meta-branch bloat** — one commit per operation adds up; periodic squash of the meta branch
  history, or accept it (these are tiny trees).
- **Forge review UX** — GitHub shows the diff against the base branch, which is what we want;
  but a reviewer looking at entry 4 of a stack sees only its own delta. The stack comment
  should link the whole chain.
- **Merge-queue interaction** — repos with required merge queues may reject stacked bases;
  detect and warn at `submit`.
- **Deleted parent branch auto-closes PRs** on GitHub — ordering constraint in `sync`.
- **Duplicate PRs from a crash mid-submit** — the dangerous window is between the forge creating
  the PR and our metadata recording it. `submit` must `resolvePR` before `createPR`, never create
  blind.
- **Ref directory/file conflicts** — `refs/.../joe/auth` and `refs/.../joe/auth/tests` cannot
  coexist, so anything that embeds a branch name in a ref path (undo snapshots) must encode it.
  Ordinary branch naming triggers this.
- **Two prstack processes in one repo** — the CLI and the desktop app are expected to run
  concurrently. Git's `index.lock` does not protect our own state files or an in-progress rebase;
  a repo-scoped advisory lock does.
- **A branch named `prstack`** makes `refs/heads/prstack/meta` uncreatable (same D/F rule).
  `doctor` should detect and explain it.

## 11. Answered questions

1. **Language and distribution** — TypeScript, bundled with esbuild. Distribution (npm package
   vs. single-file executable) is deliberately **deferred** until the CLI phase lands; `pnpm link`
   suffices until then.
2. **Shell out to `git`**, no native bindings. Portability and debuggability win; the cost is
   parsing, mitigated by using `-z` and porcelain-v2 formats everywhere they exist.
3. **The tree case is in scope for v1.** Every traversal is topological and every lifecycle test
   runs a tree as well as a line.
4. **One meta branch per repo**, sharded by stack id. Per-entry file sharding already removes the
   conflict pressure per-stack branches would buy, and one ref is far easier to discover and fetch.
5. **`absorb` is the agent workflow.** Per-entry worktrees are deferred; a single shared hidden
   worktree (§5) removes the working-tree churn that motivated them.
6. **The mock provider comes first** — no real forge until the core, CLI, and desktop plans are
   complete. The mock ships capability presets for GitHub, GitLab, and a retarget-less Gitea, so
   the degraded paths are exercised before any real provider exists.
