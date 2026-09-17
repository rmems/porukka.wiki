# Active Job Watchlist

`writ status` / `writ jobs` show the watched jobs from the state file — read-only. The file is usually empty because nothing in this repository writes it.

```bash
writ --json status
```

Output follows the [Status Schema](Status-Schema): a version-1 JSON envelope with watched jobs nested under `data`.

## Configuration

| Purpose | Default | Override |
|---|---|---|
| Watched state | platform user-data `writ/watched.json` | `WRIT_STATE_PATH`, else legacy `WH_STATE_PATH` |

## Retired

The Python-era `Watchlist` (atomic `watchlist.json` with fix-budget accounting and stack management) was removed with the Python orchestration layer (#144). There is no watchlist writer in the current tree.

See [Durable Job State Tracking](Durable-Job-State-Tracking) for the full state picture.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
