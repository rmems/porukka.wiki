# Path Sandboxing & Isolation

> [!IMPORTANT]
> Since #199 (RM-1711) writ no longer creates, places, or deletes checkouts. The host harness (Cursor, Claude Code, Codex, plain `git worktree add`, or a standalone clone) owns checkout paths, and `writ worktree register` records them in the lease store without mutating anything. The sandboxed-root rules below apply **only** to the deprecated `writ worktree create|remove|prune` path. The supervisor's `--repo` is no longer confined to `WRIT_WORKTREE_BASE`.

## Registered checkouts (current model)

- `writ worktree register [PATH]` canonicalizes the path (stripping Windows verbatim prefixes) and asks git for the top level; a directory that is not a checkout fails with `GIT_DIR_UNAVAILABLE`.
- Identity comes from the checkout's remote, or for an origin-less checkout from the directory holding its git common dir, so linked worktrees of one repository share an identity while standalone clones stay distinct.
- Registration is coordination state only. Isolation between agents comes from the lease store: one live lease per checkout path (`LEASE_CONFLICT`, #202) and owner-generation fencing — see [Lease Store and Crash Recovery](Lease-Store-and-Crash-Recovery).
- Local git/gh mutations still go through the [Safe Git Execution Policy](Safe-Git-Execution-Policy): clone destinations and `gh run download` directories must stay under the working directory (`PATH_NOT_ALLOWED`).

## Deprecated managed create

### Worktree hierarchy

Worktrees are organized in a strict four-tier hierarchy to ensure isolation between owners, repositories, and jobs:

**Standard hierarchy:** `{WRIT_WORKTREE_BASE}/{owner}/{repo}/{job_id}`

### Segment validation

Every path component (`owner`, `repo`, `job_id`) is checked: no separators (`/` or `\`), not empty, and not a special directory marker like `..` or `.`. Symlink components within the owner/repo/job segments are explicitly rejected to prevent directory traversal attacks that could escape the sandbox. Paths are canonicalized before starts-with comparisons to handle OS aliases (e.g. macOS `/var` vs `/private/var`).

On Windows, the system strips "verbatim" prefixes (e.g. `\\?\`) added by `std::fs::canonicalize`, since Git for Windows frequently rejects those paths during `worktree add`.

### Data flow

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

### Key invariants

- **Isolation:** one writable worker per assigned worktree and branch; workers never share a dirty worktree.
- **Exact-base creation:** the branch is created from a specific start point (never ambient `HEAD`), so unrelated commits cannot leak into a job.
- **No cross-boundary edits:** no `../` paths, no absolute paths outside the worktree root.
- **Ambiguous refs fail closed:** unqualified start-point names that exist under more than one Git DWIM namespace (e.g. `refs/heads/collision` and `refs/tags/collision` at different commits) are rejected before any branch, path, or worktree mutation (#173).

See [Rust Worktree Management](Rust-Worktree-Management) for registration and the deprecated create/verify lifecycle and [Runtime Paths & Data Dirs](Runtime-Paths-and-Data-Dirs) for the resolution rules.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
