# Lease Store & Crash Recovery

The lease store is writ's single coordination database: one SQLite file shared by processes on the **same host** (`crates/writ-core/src/lease/`). Checkout registration, the hook dispatcher, status, the watchlist, and `writ coord` all use it. Matching paths on different hosts do not make a shared store.

| | |
|---|---|
| **Path** | platform user-data `writ/leases.db`, overridable with `WRIT_LEASE_PATH` (see [Runtime Paths & Data Dirs](Runtime-Paths-and-Data-Dirs)) |
| **Engine** | `rusqlite`; writable opens set WAL journal mode, foreign keys on, and a 5 s busy timeout |
| **Writers** | `worktree register/unregister`, `lease reconcile`, `coord` write verbs, `hook` (worktree and subagent events), deprecated `worktree create/remove/prune` |
| **Read-only openers** | `status`, `jobs`, `watchlist`, `coord show/list/inbox`, `lease inspect` — a missing file is an empty view and is **not** created |

## Tables

| Table | Purpose |
|---|---|
| `leases` | One row per `(owner, repo_name, job_id)`: repo, branch and `branch_ref`, `worktree_path`, requested start point and resolved `start_commit`, `operation_id`, `allocation_state`, `mode`, `ttl`/`heartbeat`, reserved budget columns (`max_files`, `max_churn`, `max_fix_cycles`), `fix_cycles` with a pending journal, and `created_at`/`updated_at`/`released_at`/`tombstoned_at` |
| `allocation_ops` | Durable journal of each registration operation (kind, phase, requested/resolved start, status) |
| `agents` | Agent registry written by `SubagentStart`/`SubagentStop`: `agent_id`, `agent_type`, `session_id`, `started_at`, `stopped_at` |
| `coord_claims`, `coord_messages` | Claims and messages for `writ coord`; created by the same schema migration. See [Coordination Claims & Handoff](Coordination-Claims-and-Handoff) |

Every writable open applies the schema in one `BEGIN IMMEDIATE` transaction (base tables, crash-consistency columns, the live-path index, and the coord tables). A unique index on `worktree_path` for live rows (not released, not tombstoned) rejects a second live job on the same checkout path (#202).

## Modes and allocation states

`mode` values: `UNASSIGNED`, `WRITER_LOCKED`, `REVIEW_ONLY`, `NEEDS_HUMAN`, `BLOCKED`, `MERGE_READY`; unrecognized stored text is kept and reported as unknown. Today registration writes only `WRITER_LOCKED` (grant) and `UNASSIGNED` (release); other modes are reported if present. Status maps them to collaboration states — see [Status Schema](Status-Schema).

`allocation_state` values: `PREPARED`, `MUTATING`, `ACTIVE`, `NEEDS_ATTENTION`, `RELEASED`, `TOMBSTONED`, `ABORTED`.

## Crash-consistent registration (#203)

Registration persists the requested symbolic identity and the resolved start commit **before** the ownership mutation: prepare → mark mutating → commit. If a process dies between those steps, the row is left in a non-active state that can be classified later instead of silently adopted. #224 made grant and finalize return the row they actually wrote rather than a post-commit lookup.

## `writ lease inspect`

```bash
writ --json lease inspect --repo /path/to/repo OWNER REPO JOB [--branch B] [--path P]
```

Read-only. Reports observed git and lease identity without mutating or adopting anything. When no lease row exists, `--branch` / `--path` describe what to look for. Evidence classes: `matching`, `retryable`, `needs_attention`, `orphaned_lease`, `missing_lease`, `released`, `tombstoned`, `absent`. The owner must be allowlisted.

## `writ lease reconcile`

```bash
writ --json lease reconcile --repo /path/to/repo OWNER REPO JOB
```

Deterministic, non-destructive recovery of an interrupted registration. Outcomes (`data.outcome`): `promoted` (fully matching evidence), `retry` (no ownership mutation happened), `already_active`, `released`, `tombstoned`, or `absent`. Partial or conflicting evidence returns a `LEASE_NEEDS_ATTENTION` policy error. Released and tombstoned rows are never resurrected (`LEASE_RELEASED`, `LEASE_TOMBSTONED`). It never deletes an unproven checkout.

## Budgets

Budget columns are reserved and nullable. `fix_cycles` is the only accumulated counter and uses the same prepare/commit journal. Budget **enforcement** is planned in [#167](https://github.com/rmems/writ/issues/167). Timeout residuals never count as fix attempts.

## Related errors

| Code | When |
|---|---|
| `LEASE_CONFLICT` | An active lease already occupies the job id or checkout path |
| `LEASE_NEEDS_ATTENTION` | Reconcile found partial or conflicting evidence |
| `LEASE_RELEASED` / `LEASE_TOMBSTONED` | Reconcile or prepare tried to resurrect a released / tombstoned row |

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
