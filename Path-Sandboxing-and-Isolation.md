# Path Sandboxing & Isolation

`writ-core` (`crates/writ-core/src/paths.rs`, `worktree.rs`) is the final authority on path safety. Every worktree lives under a sandboxed root, and every path component is validated before any mutation. Hard enforcement at the binary boundary means a malformed prompt cannot bypass the sandbox.

## Worktree hierarchy

Worktrees are organized in a strict four-tier hierarchy to ensure isolation between owners, repositories, and jobs:

**Standard hierarchy:** `{WRIT_WORKTREE_BASE}/{owner}/{repo}/{job_id}`

## Segment validation

Every path component (`owner`, `repo`, `job_id`) is checked: no separators (`/` or `\`), not empty, and not a special directory marker like `..` or `.`. Symlink components within the owner/repo/job segments are explicitly rejected to prevent directory traversal attacks that could escape the sandbox. Paths are canonicalized before starts-with comparisons to handle OS aliases (e.g. macOS `/var` vs `/private/var`).

On Windows, the system strips "verbatim" prefixes (e.g. `\\?\`) added by `std::fs::canonicalize`, since Git for Windows frequently rejects those paths during `worktree add`.

## Data flow

```text
Agent / host orchestrator
        |
        v  writ worktree create --repo <base> --start-point <ref> --schema-version 2
           owner repo job_id branch
Rust writ-core
        |
        | 1. Validate owner/repo/job_id segments (no separators, no traversal)
        | 2. Canonicalize and confirm under WRIT_WORKTREE_BASE
        | 3. Resolve start point to an exact commit (fail closed on ambiguity)
        | 4. git worktree add with exact-base branch creation
        v
Sandboxed worktree at {WRIT_WORKTREE_BASE}/{owner}/{repo}/{job_id}
```

## Key invariants

- **Isolation:** one writable worker per assigned worktree and branch; workers never share a dirty worktree.
- **Exact-base creation:** the branch is created from a specific start point (never ambient `HEAD`), so unrelated commits cannot leak into a job.
- **No cross-boundary edits:** no `../` paths, no absolute paths outside the worktree root.
- **Ambiguous refs fail closed:** unqualified start-point names that exist under more than one Git DWIM namespace (e.g. `refs/heads/collision` and `refs/tags/collision` at different commits) are rejected before any branch, path, or worktree mutation (#173).

See [Rust Worktree Management](Rust-Worktree-Management) for the full create/verify lifecycle and [Runtime Paths & Data Dirs](Runtime-Paths-and-Data-Dirs) for the resolution rules.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
