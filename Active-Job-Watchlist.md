# Active Job Watchlist

`writ watchlist` is a **view** over the shared lease store (#200, RM-127), not a second store (`crates/writ/src/watchlist.rs`, `crates/writ-core/src/watchlist/`). It never writes `leases.db`, never creates `watchlist.json` or `watched.json`, and never persists GitHub data.

> [!NOTE]
> The old "watched jobs from `watched.json`" behavior is gone: collaboration status now comes from `leases.db`. The Python-era `Watchlist` (atomic `watchlist.json` with fix budgets) was removed in #144.

## Commands

| Command | GitHub probes | Persistence |
|---|---|---|
| `writ watchlist list [--owner O] [--repo R] [--job J] [--include-released]` | No | None |
| `writ watchlist check [--owner O] [--repo R] [--job J] [--include-released]` | Live `gh pr list --head` per entry | None |
| `writ watchlist check-all [--owner O] [--repo R] [--include-released]` | Same as `check`, over the full filtered set | None |
| `writ watchlist add` / `remove` | No | None — prints a hint to use `worktree register` / `unregister` |

A missing `leases.db` is an empty view and is **not** created; a dangling symlink or an invalid ancestor path is reported as an error (#219). Disallowed owners are filtered before probing, and probe policy failures become residuals (`github:owner_not_allowed:<repo>`, or `github:probe:<repo>:<message>` for other probe failures) inside a successful view rather than exit 2. Branch identity is matched exactly (#218).

## Envelope

```json
{"ok":true,"schema_version":1,"command":"cli.watchlist.list","data":{"entries":[],"coord_available":false,"github_probed":false},"error":null}
```

Each entry: `job_id`, `owner`, `repo`, `branch`, `worktree_path`, `lease_mode`, `collab_status`, `recovery_status`, `coord` overlay, optional `github` overlay, and `residual_blockers` when non-empty. `coord_available` is true when the coord tables were readable.

## `collab_status` (local, not a merge gate)

| Value | Meaning |
|---|---|
| `running` | Active writer lock, not paused or blocked |
| `waiting` | Waiting on help, a handoff ACK, a dependency, or a blocked lease |
| `paused` | Coord claim is paused; WIP preserved |
| `conflicted` | Git conflict, `NEEDS_HUMAN`, or a conflicting PR |
| `ready_for_integration` | Locally ready to integrate on the assigned branch (not GitHub-merged) |
| `released` | Lease released or unassigned; history row only |

## `recovery_status`

| Value | Meaning |
|---|---|
| `live` | Unreleased lease with an existing checkout and a fresh heartbeat (or no TTL) |
| `released` | Identity row kept after unregister |
| `stale_heartbeat` | TTL elapsed since the last heartbeat |
| `missing_checkout` | Checkout path is gone; the harness owns cleanup |
| `needs_reconcile` | Interrupted prepared / mutating / needs-attention registration — run [`writ lease reconcile`](Lease-Store-and-Crash-Recovery) |

## GitHub overlay (`check`, `check-all`)

`github` carries PR `number`, `title`, `url`, `branch`, `base`, `state` (`OPEN`/`MERGED`/`CLOSED`), `check_status`, `mergeable`, `is_draft`, and residuals. `check_status` values: `healthy`, `pending`, `failed`, `residual`, `conflict`, `merged`, `closed`, `unknown`. Residuals use prefixed codes such as `class_a:…`, `class_b:…`, `class_c:…`, `review:…`, `conflict:mergeable` (see [CI Classification Taxonomy](CI-Classification-Taxonomy)). Local `ready_for_integration` is independent of GitHub `MERGED`.

See [Durable Job State Tracking](Durable-Job-State-Tracking) for how this fits with `writ status`.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
