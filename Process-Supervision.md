# Process Supervision

`writ supervisor run` spawns one child under a named timeout policy (`crates/writ-core/src/supervisor.rs`, `supervisor_cmd.rs`, `timeout_policy.rs`). Hang recovery, stall detection, and the named policy landed in #177 and #180; cancellation during output drain was contained in #220. The operator contract is the repo's [`docs/timeout-policy.md`](https://github.com/rmems/writ/blob/main/docs/timeout-policy.md).

A timeout or hang is a **recovery and handoff event**. The supervisor never retries, merges, bare-force-pushes, deletes a harness checkout, rewrites leases, or invents a SHA. Re-dispatch belongs to the host harness.

```bash
writ supervisor run --timeout 600 --idle 120 --grace 5 --progress-secs 15 -- cargo test --workspace
```

## Options and defaults

| Option | Env | Default | Meaning |
|---|---|---|---|
| `--timeout` | `WRIT_SUPERVISOR_TIMEOUT_SECS` | `0` (off) | Hard wall clock for the run, **including** max-parallel permit wait |
| `--idle` (alias `--stall`) | `WRIT_SUPERVISOR_IDLE_SECS` | `0` (off) | Hang detector: child alive but no captured stdout/stderr since spawn |
| `--step` | `WRIT_SUPERVISOR_STEP_SECS` | `0` (off) | Per-step cap; child sees `min(remaining worker, step)` |
| `--orchestrator` | `WRIT_SUPERVISOR_ORCHESTRATOR_SECS` | `0` (falls back to `--timeout`) | Overall wait budget |
| `--grace` | `WRIT_SUPERVISOR_GRACE_SECS` | `5` | Seconds between soft cancel and kill; `0` kills immediately |
| `--progress-secs` | `WRIT_SUPERVISOR_PROGRESS_SECS` | `15` | Progress ticks on stderr; `0` disables |
| `--max-redispatch` | `WRIT_SUPERVISOR_MAX_REDISPATCH` | `1` | Harness retry budget recorded on the policy. The supervisor itself never retries |
| `--expected-branch` | — | — | Required for **direct mutating git** commands; checked after the permit is held, immediately before spawn |
| `--repo` | — | `.` | Child working directory; must be an existing directory (`PATH_NOT_ALLOWED` otherwise). It does **not** need to be under `WRIT_WORKTREE_BASE` |
| `--max-parallel` | — | `1` | Concurrent children **in this process** only; no cross-process coordination |

`timeout_policy.rs` also defines `WRIT_SUPERVISOR_STALL_SECS` as a named alias constant, but the CLI at `ce57005` binds only `WRIT_SUPERVISOR_IDLE_SECS` for `--idle`/`--stall`.

## Stuck classes (`timeout_class`)

| Class | When |
|---|---|
| `hard` | Elapsed ≥ worker / step / orchestrator limit |
| `idle` | No captured output for `--idle` seconds after spawn |
| `lost_child` | `wait` failed without a terminal status |
| `permit_wait` | Wall clock fired before spawn (`recovery_stage: none`) |
| `redispatch_exhausted` | Harness-side only (`RedispatchBudget`); the supervisor never emits it |

## Recovery

1. Detect hard, idle, or lost-child.
2. Soft cancel: Unix `SIGTERM` to the process group. Windows has no group signal; it waits `grace`.
3. Kill: Unix `SIGKILL` to the group (also when the leader exits during grace, to contain descendants); Windows kills only the **direct child**, so grandchildren may survive. After reaping, Drop is disarmed so a reused PID is not killed.
4. Report: `timed_out`, `killed`, `error_code`, `timeout_class`, `recovery_stage` (`none` / `graceful_cancel` / `kill`), `elapsed_ms`, `residual`. No SHA fields.
5. Pipe drain is always bounded: by the wall-clock deadline, or 30 s when unlimited.

Progress ticks go to stderr only, e.g. `supervisor: active=1/2 elapsed=12s idle=3s step=running` (steps: `permit_wait`, `running`, `recovering`, `draining`).

Timeout residuals never count toward a fix cap (`counts_toward_fix_cap` is always `false`).

## Policy on supervised commands

Direct `git` / `gh` children go through the [Safe Git Execution Policy](Safe-Git-Execution-Policy) checks before spawn; local merge/pull WIP checks run after permit acquisition, then the expected branch. Host scripts and interpreters can be supervised, but their nested commands and opaque API payloads are not recursively inspected.

## Exit codes

Human mode: child exit code, `124` on timeout/kill, `1` on spawn failure. JSON mode: `0` for a completed supervised run even when the payload records child failure or timeout; policy errors exit `2`.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
