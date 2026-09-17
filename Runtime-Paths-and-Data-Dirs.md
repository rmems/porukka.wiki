# Runtime Paths & Data Dirs

`writ-core` (`crates/writ-core/src/paths.rs`) resolves all runtime paths with platform-aware user-data resolution: XDG on Linux, Application Support on macOS, AppData on Windows. Never assume a Linux-only home-directory layout when an OS API is available.

## Resolution table

| Purpose | Default | Override |
|---|---|---|
| Worktree root | platform user-data `writ/worktrees` | `WRIT_WORKTREE_BASE`, else legacy `WH_WORKTREE_BASE` |
| Job worktree | `{worktree root}/{owner}/{repo}/{job_id}` | Derived only; must remain sandboxed |
| Watched state | platform user-data `writ/watched.json` | `WRIT_STATE_PATH`, else legacy `WH_STATE_PATH` |
| Rust binary resolution | `writ` on `PATH` | `WRIT_BIN` |

## Legacy fallback

If the new `writ` data root is absent and a pre-rename `worktrees-hives` root still exists, the path resolver keeps using the legacy root so an upgrade does not hide existing state or worktrees. This is a **read/fallback, not an automatic directory move**. `WH_STATE_PATH` and `WH_WORKTREE_BASE` are honoured when the corresponding `WRIT_*` variable is unset. The supervisor still has its own `WRIT_WORKTREE_BASE` resolver until [#152](https://github.com/rmems/writ/issues/152).

## Path normalization

On Windows, "verbatim" prefixes (e.g. `\\?\`) added by `std::fs::canonicalize` are stripped, since Git for Windows frequently rejects those paths during `worktree add`. Paths are canonicalized before starts-with sandbox comparisons to handle OS aliases (e.g. macOS `/var` vs `/private/var`).

See [Path Sandboxing & Isolation](Path-Sandboxing-and-Isolation) for the segment validation rules.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
