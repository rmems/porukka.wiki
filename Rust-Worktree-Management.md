# Rust Worktree Management

`WorktreeManager` in `writ-core` (`crates/writ-core/src/worktree.rs`) owns the isolated worktree lifecycle: `create`, `list`, `remove`, `prune`. It is the security boundary for filesystem mutation — branch identity, path sandboxing, and start-point verification all happen here.

## Create: exact-base identity

```bash
writ --json worktree create --schema-version 2 \
  --repo /path/to/repo --start-point origin/main \
  acme example-org job-42 hive/issue-42-example
```

Positional args: `<owner> <repo_name> <job_id> <branch>`. The worktree lands at `{WRIT_WORKTREE_BASE}/{owner}/{repo}/{job_id}`.

- **`--schema-version 2` is required to create.** Schema v1 returns an upgrade error; v1 was the scaffold-era boundary, v2 is the exact-base boundary (`contract.rs`: `SCHEMA_VERSION = 1`, `EXACT_BASE_SCHEMA_VERSION = 2`).
- **`--start-point` is required.** The branch is created from a specific start point — never from a dirty ambient `HEAD` — so unrelated commits cannot leak into a job.
- **Ambiguous refs fail closed** (#173): unqualified names that exist under more than one Git DWIM namespace (e.g. `refs/heads/collision` and `refs/tags/collision` at different commits) are rejected in `resolve_start_commit` **before any branch, path, or worktree mutation**.
- **Verified reclaim:** an existing worktree branch without a durable identity proving safe resume ownership fails with `WORKTREE_RESUME_UNPROVEN`.
- **Exact-base creation identity** is enforced: a newly created, unpublished assigned branch must equal the verified remote-base commit before edits (#131).

## Fork PR import

`--pr-number <n>` materializes `refs/pull/<n>/head` from `origin` into an isolated `refs/writ/import` namespace, peels it to a commit, and requires equality with the expected full object ID before any worktree mutation. The source remote must be `origin` (`UNAUTHORIZED_SOURCE` otherwise). See [Fork PR Head Import](Fork-PR-Head-Import).

## Lifecycle

| Command | Meaning |
|---|---|
| `writ worktree create` | Exact-base create (schema v2 + start point required) |
| `writ worktree list` | List worktrees under the configured base |
| `writ worktree remove` | Remove a worktree; via the Phase 1 hook dispatcher this also releases the lease (identity kept for verified reclaim) |
| `writ worktree prune` | Prune stale worktree metadata |

## Rollback

On create failure, the partially created branch is removed (`branch -D`) so a failed job never leaves an orphan branch behind.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
