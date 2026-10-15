# Commands Reference

Implemented `writ` surface at main @ `ce57005`. `writ --help` and `crates/writ/src/main.rs` are authoritative; the repo's [`docs/cli-contract.md`](https://github.com/rmems/writ/blob/main/docs/cli-contract.md) records exit and persistence behavior.

Global options: `--json` (emit versioned envelopes; may appear before or after the subcommand) and `--allowed-owners <OWNERS>` (comma-separated; overrides `WRIT_ALLOWED_OWNERS` / `WH_ALLOWED_OWNERS`; an empty value still denies).

## Command matrix

| Command | State | JSON `command` (schema) | Exit | Persistence / effects |
|---|---|---|---|---|
| `writ` (no subcommand) | Current | `cli.bootstrap` (v1) | 0 | None |
| `writ status` / `writ jobs` | Current, read-only | `cli.status` / `cli.jobs` (**v2** success and failure) | 0 on readable or missing store; 1 on load/query failure | Reads `leases.db`; a missing store is an empty view and is not created. See [Status Schema](Status-Schema) |
| `writ ci classify [--file PATH]` | Current | `ci.classify` (v1) | 0; 1 for invalid/missing input or input over 4 MiB (`CLASSIFY_INPUT_INVALID`) | Pure classification of `gh pr checks` / `statusCheckRollup` JSON (stdin when `--file` omitted). See [CI Classification Taxonomy](CI-Classification-Taxonomy) |
| `writ git-safe [--expected-branch B] [--repo DIR] <git args>` | Current | `git.safe` (v1) on execution; validation failures have no envelope | Child code 1–255 propagated; policy rejection 2 | Runs the admitted `git` subprocess. See [Safe Git Execution Policy](Safe-Git-Execution-Policy) |
| `writ gh-safe <gh args>` | Current | `gh.safe` (v1) on execution | Same as `git-safe` | Runs the admitted `gh` subprocess; GitHub owns remote permission |
| `writ supervisor run …` | Current | `supervisor.run` (v1) | Human mode: child code, 124 on timeout/kill, 1 on spawn failure. JSON mode: 0 for a completed run even if the child failed; policy errors 2 | No coordination writes. See [Process Supervision](Process-Supervision) |
| `writ worktree register PATH [--job ID]` | Current | `worktree.register` (v1) | 0; 1 operational; **2** `LEASE_CONFLICT` when another checkout path holds the active lease | Writes a lease row for an existing checkout; never touches files or branches |
| `writ worktree unregister PATH` | Current | `worktree.unregister` (v1) | 0; 1 | Releases the lease row; identity kept for verified reclaim |
| `writ worktree inspect PATH` | Current, read-only | `worktree.inspect` (v1) | 0; 1; **2** `GIT_DIR_UNAVAILABLE` for a non-git path | No store access |
| `writ worktree list` | Current | `worktree.list` (v1) | 0; 1 | Reads lease rows, but opens the store **writable** (creates `leases.db` and schema if missing) |
| `writ lease inspect --repo R OWNER REPO JOB [--branch B] [--path P]` | Current | `lease.inspect` | 0; 1; 2 on policy | Read-only identity report. See [Lease Store & Crash Recovery](Lease-Store-and-Crash-Recovery) |
| `writ lease reconcile --repo R OWNER REPO JOB` | Current | `lease.reconcile` | 0; 1; 2 on policy | Promotes a fully matching interrupted registration, retries only when no ownership mutation happened, else marks needs-attention. Never deletes checkouts |
| `writ coord announce\|show\|list\|inbox\|send\|ack\|pause\|handoff` | Current | `coord.<verb>` | 0; 1; 2 on policy (`COORD_*`, `OWNER_NOT_ALLOWED`) | Same-host claims/messages in `leases.db`. `show`/`list`/`inbox` open read-only. See [Coordination Claims & Handoff](Coordination-Claims-and-Handoff) |
| `writ watchlist list\|check\|check-all` | Current view | `cli.watchlist.list` / `.check` / `.check_all` (v1) | 0; 1. Policy-denied GitHub probes become residuals, not exit 2 | Read-only lease-store view; `check*` adds an unpersisted live GitHub overlay. See [Active Job Watchlist](Active-Job-Watchlist) |
| `writ watchlist add\|remove` | Compatibility no-op | `cli.watchlist.add` / `.remove` | 0 | Never persists; prints a hint to use `worktree register` / `unregister` |
| `writ attribution format --body …` | Current | `attribution.format` (v1) | 0; 1 | Pure formatting. See [Agent Attribution Logging](Agent-Attribution-Logging) |
| `writ install [--settings P] [--writ-bin P]` | Current | `cli.install` (v1) on success; failures have no envelope | 0; 1 | Idempotently writes the hook block into Claude Code settings. See [Hook Dispatcher (Phase 1)](Hook-Dispatcher-Phase-1) |
| `writ hook` | Current | No envelope, even with `--json` | 0 allow/no-op; 2 block | `PreToolUse` checks; `SubagentStart/Stop` write the `agents` table; `WorktreeCreate/Remove` are coordination-only |
| `writ worktree create … --schema-version 2 --start-point …` | **Deprecated** (#199) | `worktree.create` (v2 when selected; default v1 request returns an upgrade error) | 0; 1; 2 | Legacy managed lifecycle: creates git worktree + branch and registers a lease |
| `writ worktree remove PATH [--force]`, `prune --repo R` | **Deprecated** (#199) | `worktree.remove` / `worktree.prune` | 0; 1; 2 | Legacy git worktree mutation; open the lease store writable; `remove` releases the lease |

General rules: policy violations exit **2** and print `writ: policy violation [CODE]: …` to stderr. For worktree, lease, coord, attribution, watchlist, and status commands under `--json`, dispatch errors also emit a failure envelope on stdout. `git-safe`/`gh-safe` validation failures and `install` failures print to stderr only. Clap syntax errors happen before dispatch.

```console
$ writ --json git-safe push --force
writ: policy violation [BARE_FORCE_PUSH]: bare --force/-f is not allowed; use --force-with-lease only

$ writ --json gh-safe pr checkout 1
writ: policy violation [MERGE_BLOCKED]: gh command changes the local checkout; use assigned-branch git operations
```

## Supervisor options

`--timeout`, `--idle` (alias `--stall`), `--step`, `--orchestrator`, `--grace`, `--progress-secs`, `--max-redispatch`, plus `--expected-branch`, `--repo`, `--max-parallel` (default 1, process-local). Defaults and env vars: [Process Supervision](Process-Supervision).

## Attribution options

`--body` (required), `--agent-id`, `--commit-sha`, `--placement footer|header`, `--task`, `--branch`, `--session`, `--pr-comment`.

## Removed hive verbs

Milestone A skill stubs used `discover`, `add`, `check`, `check-all`, `list` as top-level verbs. They are **not** `writ` commands; they were removed with the Python orchestrator (#144). (Note: `writ watchlist check` / `check-all` are unrelated, current view commands.)

| Old verb | Use instead |
|---|---|
| `discover` | Host GitHub/Linear tools |
| `add` | Harness creates the checkout, then `writ worktree register` |
| `check` / `check-all` | `writ watchlist check` / `check-all` for a status overlay; companion `babysit-pr` for monitoring |
| `list` | `writ status` / `writ jobs` / `writ worktree list` / `writ watchlist list` |

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
