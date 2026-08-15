# Phase 3 — CLI

**Goal:** `prstack` exposes the Phase 1–2 operations with a surface an agent can drive blind:
`--json` everywhere, stable exit codes, resumable verbs that mirror git's own vocabulary.

Prereqs: [Phase 2](./2-mock-forge.md). Design reference:
[`stacking-system-design.md`](../stacking-system-design.md) §5, §8.
Review that shaped this plan:
[`2026-08-15-plan-pressure-test.md`](../research/2026-08-15-plan-pressure-test.md).

## 3.1 Framework & conventions

- [ ] Argument parsing: a small dependency-light parser (or hand-rolled) over a heavyweight
      framework — the surface is fixed and startup time matters for an agent calling it in a loop.
- [ ] **Global flags on every command:** `--json`, `--dry-run` (where meaningful), `--quiet`,
      `--no-color`, `--repo <path>`, `--stack <id>`.
- [ ] `--json` prints **exactly one** JSON object to stdout and nothing else; all human text,
      progress, and warnings go to stderr. An agent parsing stdout must never see a stray line.
- [ ] Every JSON payload has `{ ok, command, schemaVersion, data?, error? }`. Errors are
      `{ code, message, hint?, resumable? }` with a stable `code` string.
- [ ] Stable exit codes, documented in `docs/cli.md`:
      `0` ok · `1` generic error · `2` usage error · `3` conflict (resumable) · `4` dirty
      worktree · `5` push rejected / lease failure · `6` forge auth · `7` drift detected ·
      `8` another prstack operation is in progress (repo lock held).
- [ ] `ProgressEvent`s from the ops layer (Phase 1 §1.8) render to **stderr** as they arrive, so a
      long restack is not a silent hang. `--json` still emits its single object at the end.
- [ ] Colorized human output only when stdout is a TTY.

## 3.2 Commands

Each maps to a Phase 1/2 op; the CLI layer is argument parsing, formatting, and exit codes only —
**no stack logic in `packages/cli`**. The op each command calls is named here so the "no logic in
the CLI" rule stays checkable.

| Command | Op |
|---|---|
| `init [--trunk main] [--forge mock]` | `initRepo` (P1 §1.8) |
| `new <name> [--parent X] [--title …]` | `newEntry` (P1) |
| `list` / `log` | metadata read (P1 §1.4) |
| `status [--json] [--paths <p>...]` | read + `doctor` (P1) |
| `checkout <entry>` | `checkout` (P1) |
| `whose <path>...` | `whose` (P1 §1.8) |
| `absorb [--dry-run] [--onto <entry>] [--from <ref>]` | `absorb` (P1 §1.7) |
| `move <entry> --parent Y` | `move` (P1) |
| `reorder <a> <b>` | `reorder` (P1) |
| `split <entry>` / `squash <entry>...` | `split` / `squash` (P1 §1.8) |
| `restack [--continue \| --abort]` | restack engine (P1 §1.6) |
| `submit [--draft] [--all] [<entry>...] [--dry-run]` | `submit` (P2 §2.3) |
| `sync [--dry-run]` | `sync` (P2 §2.4) |
| `adopt <pr>...` | `adopt` (P2 §2.5) |
| `undo [--list] [<seq>]` | `undo` (P1 §1.5) |
| `doctor [--fix]` | `doctor` (P1) |

- [ ] `continue` / `abort` as top-level aliases dispatching to whatever operation is in progress
      (restack **or** absorb) — an agent already knows these verbs from git and will reach for
      them first.
- [ ] `status` is the single most important command for an agent: cache-backed, no network unless
      `--fetch`, and it must hold to the **<200 ms warm** budget from Phase 1 §1.8. Assert it.

## 3.3 Agent affordances

- [ ] `Stack-Entry:` trailer support end-to-end: `prstack new` prints the trailer to use;
      `status --json` reports it per entry; `absorb` consumes it.
- [ ] `prstack status --json` includes `suggestedTrailer` for the current entry.
- [ ] **Path ownership is opt-in, not part of the default `status` payload.** Computing it means
      diffing every entry against its base — six diffs on a six-entry stack, on every call, in the
      hot loop of an agent. `status --paths <p>...` computes it for the paths that matter, and
      `whose` remains the dedicated command.
- [ ] Ownership is reported as a **ranked list per path** with a reason, mirroring the `whose` op.
      Two entries touching one file is normal; a flat `path → entry` map would encode a
      uniqueness that does not exist.
- [ ] Resumable operations write `.git/prstack/*-state.json` and every blocking error carries
      `resumable: true` plus the exact command to run next.
- [ ] Exit code `8` (lock held) names the holding operation and pid in `error.hint`, so an agent
      can wait rather than retry-loop.
- [ ] `--dry-run` output is the *same shape* as the real run's, with `applied: false`.

## 3.4 Docs

- [ ] `docs/cli.md` — full command reference, JSON schemas, exit codes.
- [ ] `docs/agent-guide.md` — the short version an agent should be pointed at: use `status
      --json`, tag commits with `Stack-Entry:`, run `absorb`, never checkout. State plainly that
      `restack`/`absorb` do their work in a hidden worktree (P1 §1.2) and leave the agent's
      checkout and working tree untouched — that guarantee is the reason the workflow is safe.
- [ ] Update `CLAUDE.md` to reference `docs/agent-guide.md` once it exists.

## 3.5 Tests

- [ ] Command-level integration tests invoking the built bundle as a subprocess against temp
      repos + the mock forge — not by importing the CLI module. Subprocess tests are the only
      ones that catch argv, exit-code, and stdout/stderr-separation bugs.
- [ ] Snapshot every `--json` payload; a schema change must be a visible diff.
- [ ] Assert stdout is valid JSON and nothing else under `--json`, for **every** command,
      including error paths and the progress-emitting ones.
- [ ] Every documented exit code is produced by at least one test, including `8`.
- [ ] Windows: paths with spaces and backslashes, CRLF-tolerant output assertions.
- [ ] `status` warm-path timing assertion (generous ceiling, so it catches an order-of-magnitude
      regression rather than flapping).
- [ ] An end-to-end "agent script": build a 3-entry tree, make commits with trailers on one
      branch — **including one tagged for an ancestor** — absorb, restack, submit, merge, sync,
      using only `--json` and never `checkout`. Assert at the end that the working tree is clean
      and HEAD is on the same branch it started on.

## Done when

Claude Code can drive a complete stack through the CLI using only `--json` output, without ever
checking out a branch and without its working tree or HEAD moving underneath it, and the
agent-script test proves it.
