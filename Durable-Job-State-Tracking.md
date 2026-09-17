# Durable Job State Tracking

Job state in `writ` is deliberately thin today — and honestly documented as such in `AGENTS.md`.

## What exists

- **`watched.json` (read-only).** `state.rs` only *reads* `~/.local/share/writ/watched.json` (overridable with `WRIT_STATE_PATH`, legacy `WH_STATE_PATH` if unset). **No writer exists.** Nothing in this repository writes the file; `writ status` / `writ jobs` show its contents (usually empty) per the [Status Schema](Status-Schema).
- **`leases.db` (skeleton).** Phase 1 hook admission uses a minimal SQLite lease store (`crates/writ-core/src/lease.rs`): `WorktreeCreate` writes a row; `WorktreeRemove` releases it without deleting the identity, so verified reclaim can prove ownership. Budget columns are reserved and nullable — **not enforced**. This is the M1 seed for coordination state, not the full store.

## What does not exist (planned)

- A job-state writer, agent registry, lease budgets (#167), or the M3/M4 cross-repo lease/state + MCP store. See [#1](https://github.com/rmems/writ/issues/1) for the product epic and [#124](https://github.com/rmems/writ/issues/124) for the current phase.

## Retired

The Python-era split (`watchlist.json` vs `watched.json`, `Watchlist`/`ClaimManager` Python classes) was removed with the Python orchestration layer (#144). There is no Python state store in the current tree.

> [!NOTE]
> Do not treat `watched.json` as a writer API. The planned durable store is SQLite leases, not a new JSON path.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
