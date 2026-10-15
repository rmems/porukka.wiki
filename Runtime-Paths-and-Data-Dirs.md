# Runtime Paths & Data Dirs

`writ-core` (`crates/writ-core/src/paths.rs`) resolves runtime paths with platform-aware user-data directories: `XDG_DATA_HOME` (or `~/.local/share`) on Linux, Application Support on macOS, `APPDATA` on Windows, with fallbacks when those are unset.

## Resolution table

| Purpose | Default | Override |
|---|---|---|
| State root | `{user_data}/writ` | — (legacy fallback below) |
| Lease store | `{state root}/leases.db` | `WRIT_LEASE_PATH` |
| Watched state (legacy reader only) | `{state root}/watched.json` | `WRIT_STATE_PATH`, else `WH_STATE_PATH` |
| Deprecated managed-worktree root | `{state root}/worktrees` | `WRIT_WORKTREE_BASE`, else `WH_WORKTREE_BASE` |
| Deprecated job worktree | `{worktree root}/{owner}/{repo}/{job_id}` | Only for `worktree create`; `register` accepts any path |
| Rust binary | `writ` on `PATH` | `WRIT_BIN` |

The lease store path is resolved independently of the worktree base, so every coordination command sees the same store. Empty override values are treated as unset. The supervisor no longer constrains `--repo` to the worktree root.

## Legacy fallback

If `{user_data}/writ` is absent and a pre-rename `{user_data}/worktrees-hives` root exists, the resolver keeps using the legacy root (for `watched.json`, `leases.db`, and `worktrees`) so an upgrade does not hide existing state. This is a read/fallback, not an automatic move. New installs use `writ`.

## Path normalization

On Windows, verbatim prefixes (`\\?\`) added by `std::fs::canonicalize` are stripped because Git for Windows often rejects them. Path equality accepts a raw match first and otherwise compares canonicalized paths, so symlinked prefixes and Windows verbatim spellings agree.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
