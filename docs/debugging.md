# Debugging Guide & Lessons Learned

A running log. Append to it whenever a non-obvious bug is diagnosed. Newest entries at the top
of the Log section. Keep entries short: **symptom → root cause → how it was found → fix**.

## How to debug this project

### Reproducing stack operations
- Every git operation shells out. Set `PRSTACK_DEBUG_GIT=1` to log each invoked command line,
  its exit code, and its stderr. This is almost always the fastest first step — most bugs here
  are "we ran the wrong `git rebase --onto` arguments".
- Use the **mock forge provider** (`PRSTACK_FORGE=mock`) to exercise submit/sync paths without
  network or credentials. It is deterministic and scriptable.
- Integration tests build throwaway repos in a temp dir. Pass `PRSTACK_KEEP_TMP=1` to leave the
  repo on disk so you can `cd` into it and inspect refs after a failure.

### Inspecting state
- `prstack status --json` is the machine-readable dump of what the tool *believes*.
- `git log --oneline --graph --all` plus `git for-each-ref refs/prstack/` shows what is
  *actually* true. Drift between these two is the single most common class of bug.
- Metadata lives on the orphan `prstack/meta` branch. Read it without checking it out:
  `git show prstack/meta:stacks/<id>/stack.json`.
- Undo snapshots are under `refs/prstack/undo/<seq>/` with **encoded** branch names plus a
  manifest blob; a bad restack is recoverable. They are per-clone and never pushed.
- History rewriting happens in the hidden worktree at `.git/prstack/worktree` — if a rebase looks
  stuck, that is the tree to inspect, not the user's checkout.

### Things that have bitten us generally
- **Merge-base is not trustworthy** after a squash-merge or force-push. Always use the recorded
  `base` SHA on an entry, never a recomputed merge-base.
- **`rebase --onto <new> <base> <branch>` with a `base` that is not an ancestor of `branch`
  replays the wrong commit range and does not error.** Check `isAncestor` first. Symptoms show up
  much later as commits that belong to another entry.
- **Windows paths and line endings.** Tests must not assume `/` separators or LF-only output
  from git. Normalize before comparing.
- **`git` writes useful information to stderr on success** (e.g. rebase progress). Do not treat
  non-empty stderr as failure; check the exit code.

### Gotchas identified up front (not yet observed in the wild)

From the 2026-08-15 plan review. Recorded here because each one costs hours the first time.

- **Ref D/F conflicts.** `refs/x/joe/auth` and `refs/x/joe/auth/tests` cannot coexist; `update-ref`
  refuses. Any ref path built from a branch name must encode it. A branch literally named
  `prstack` likewise blocks `refs/heads/prstack/meta`.
- **`--force-with-lease` without a value is weaker than it looks** — the lease is checked against
  the remote-tracking ref, which any background `git fetch` may already have advanced. Pair it with
  `--force-if-includes` (git 2.30+). For a branch that does not exist on the remote yet, the form
  is `--force-with-lease=<ref>:` (empty expectation); a bare lease errors there.
- **A test that unexpectedly reaches a remote will *hang*, not fail**, unless `GIT_TERMINAL_PROMPT=0`
  and the askpass variables are set. On Windows it can open a credential dialog on a CI runner.
- **`GIT_CONFIG_GLOBAL` does not cover the system config** — `GIT_CONFIG_NOSYSTEM=1` is separate,
  and Git for Windows reads `.gitconfig` via both `HOME` and `USERPROFILE`.
- **A leading `-` in a branch name is still parsed as an option** even when arguments are passed
  as an argv array. Validate with `git check-ref-format --branch`; use `--` separators.
- **Percent-encoding does not make a name case-unique.** `Feature` and `feature` collide on a
  case-insensitive filesystem. Safe inside git trees (never checked out), unsafe the moment a
  cache writes them as filenames — hash cache keys instead.
- **`git rebase` dropping duplicate commits by patch-id is not a guarantee.** It only holds when
  the patches are identical, which stops being true after a conflicted cherry-pick. `absorb`
  therefore rebuilds affected entries by explicit trailer-filtered cherry-pick rather than
  relying on the dedup.

## Log

_(no entries yet — add one the first time something surprises you)_
