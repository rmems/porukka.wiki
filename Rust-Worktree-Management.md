# Rust Worktree Management

> [!IMPORTANT]
> **Managed worktree lifecycle retired** by #199 (RM-1711). The harness (Cursor, Claude Code, Codex, or plain `git worktree add`) creates, places, and deletes checkouts. `writ` registers them. `writ worktree create|remove|prune` remain only as **deprecated** compatibility paths.

## Current: checkout registration (`crates/writ-core/src/checkout.rs`)

`CheckoutRegistry` sits on the shared lease store. Registration is coordination-state only: it never creates, moves, renames, fetches, resets, or deletes anything. Any path works — a linked worktree, the primary checkout, or a standalone clone; dirty or detached checkouts register too.

```bash
git -C /path/to/repo worktree add /path/to/job-42 -b task/RM-42-example origin/main
writ --json worktree register /path/to/job-42 --job RM-42
```

| Command | Meaning |
|---|---|
| `writ worktree register PATH [--job ID]` | Inspect the checkout and write or refresh its lease row keyed on `(owner, repo_name, job_id)`. `--job` defaults to the checkout directory name. |
| `writ worktree unregister PATH` | Release the lease row whose recorded path matches. Files, branches, and WIP are untouched; identity is kept so a later register can prove ownership. |
| `writ worktree inspect PATH` | Read-only: canonical path, git common dir, linked-worktree flag, branch (or detached), `HEAD`, `origin` slug, derived owner/repo, dirty flag. No store access. |
| `writ worktree list` | Active (unreleased) registrations from the store. Opens the store writable, so it creates `leases.db` if missing. |

### Identity rules

- **Owner/repo** come from `origin` when it parses as a GitHub slug; otherwise owner is `local` and repo is the directory holding the git common dir, so linked worktrees of one repository share an identity while standalone clones stay distinct.
- **Detached HEAD** records the branch sentinel `(detached)` alongside the head commit.
- **Re-register** of an active row must match the recorded identity, else it fails; a released row is re-granted; a tombstoned row is refused.
- **Interrupted registration** (prepared / mutating / needs-attention rows) is reconciled first. See [Lease Store & Crash Recovery](Lease-Store-and-Crash-Recovery).
- **One live job per checkout path** (#202): a unique index on live `worktree_path` makes registering a second job on the same path fail with `LEASE_CONFLICT` (exit 2).

## Deprecated: managed lifecycle (`crates/writ-core/src/worktree.rs`)

`WorktreeManager` still implements the pre-#199 path for callers that depend on it:

```bash
writ --json worktree create --schema-version 2 \
  --repo /path/to/repo --start-point origin/main \
  acme example-org job-42 hive/issue-42-example
```

- Positional args `<owner> <repo_name> <job_id> <branch>`; the worktree lands at `{WRIT_WORKTREE_BASE}/{owner}/{repo}/{job_id}` under the [path sandbox](Path-Sandboxing-and-Isolation).
- `--schema-version 2` and `--start-point` are required. The default v1 request returns an upgrade error. Ambiguous unqualified start points fail closed (#173).
- Owner must be in the allowlist (`OWNER_NOT_ALLOWED`; an empty list denies).
- Existing branches are reclaimed only when a durable lease identity plus branch and upstream checks prove the ref still belongs to this job; foreign, moved, or concurrently adopted branches fail closed (`WORKTREE_RESUME_UNPROVEN`). #174 added a verified reclaim of an owned branch after `remove`.
- Creation postconditions and residual-state checks parse NUL-delimited `git worktree list --porcelain -z` output (`porcelain.rs`), hardened in #172 so newline-containing paths stay in one record.
- On failure, residual evidence (path, branch, commits, registration) is reported with `cleanup_performed: false`.
- `--pr-number`, `--source-remote`, `--head-repo`: [Fork PR Head Import](Fork-PR-Head-Import).
- `worktree remove PATH [--force]` and `worktree prune --repo R` mutate git worktree metadata **and** open the lease store writable; `remove` releases the lease after removal (or when the path is already gone). Prefer `unregister` when only the lease should change.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
