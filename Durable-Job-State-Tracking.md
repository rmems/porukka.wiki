# Durable Job State Tracking

Durable job state lives in **one SQLite lease store** (`leases.db`) shared by processes on the same host. Every status surface is a view of it. See [Lease Store & Crash Recovery](Lease-Store-and-Crash-Recovery) for the schema.

## What exists at `ce57005`

| Surface | Role |
|---|---|
| `leases` rows | Who owns which `(owner, repo, job)` checkout and branch, with crash-consistent allocation states (#203) |
| `agents` rows | Agent registry from `SubagentStart` / `SubagentStop` hooks |
| `coord_claims` / `coord_messages` | Declared paths, intent, pause, help, dependency, blocker, handoff, ack ([Coordination Claims & Handoff](Coordination-Claims-and-Handoff)) |
| `writ status` / `writ jobs` | Stable JSON v2 snapshot of leases + agents (#201). Missing store = empty view, not created. See [Status Schema](Status-Schema) |
| `writ worktree list` | Active registrations (opens the store writable) |
| `writ watchlist` | Collaboration view with optional coord and live GitHub overlays (#200). See [Active Job Watchlist](Active-Job-Watchlist) |

Status maps lease `mode` to `collaboration_state` (`WRITER_LOCKED` → `running`, `NEEDS_HUMAN` → `waiting`, `REVIEW_ONLY` → `paused`, `BLOCKED` → `conflicted`, `MERGE_READY` → `ready_for_integration`, `UNASSIGNED` → `unassigned`). `process_state` and `ci_class` serialize as `unknown` for lease-backed rows; status never invents process or CI outcomes.

## Leftovers

- **`watched.json`** — `state.rs` still only *reads* it (`WRIT_STATE_PATH`, else `WH_STATE_PATH`). It is superseded by the lease store, has no writer, and is **not** the status authority.

## Not implemented

- Lease budget enforcement ([#167](https://github.com/rmems/writ/issues/167)); budget columns are reserved.
- Cross-host coordination.
- Populating status's `declared_paths` / `handoff` / `blocker` / `agent_id` fields from coord tables (they are `null` today).

## Retired

The Python-era split (`watchlist.json` vs `watched.json`, `Watchlist` / `ClaimManager` classes) was removed with the Python layer (#144).

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
