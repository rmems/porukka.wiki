# Process Supervision

`writ supervisor run --timeout <secs> …` spawns a child process with a wall-clock timeout (`crates/writ-core/src/supervisor.rs`). It is implemented, not reserved — **do not improvise a second timeout path in the CLI**.

## Semantics

- Unix: kills the **process group** on timeout, so forked grandchildren die with the parent.
- Windows: kills only the **direct child** — grandchildren may survive.
- Path sandboxing applies: a supervised `--repo` outside the allowed sandbox is rejected with `PATH_NOT_ALLOWED`.

## When to use it

Long-running agent-spawned commands (test suites, builds, watchers) get a hard wall-clock bound instead of relying on the agent host to notice a hang. The supervised child runs through the same allowlisted `git`/`gh` boundary as everything else in `writ-core`.

## Boundaries

- Timeout is a wall-clock kill, not a graceful shutdown contract — assume the child is terminated, not asked to exit.
- The supervisor does not merge, branch-verify, or manage state; it supervises one child process. That is its entire job.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
