# Issue to Pull Request Pipeline

The current operator pipeline is **Task → tested commit → PR handoff**, documented in [`docs/workflows/safe-issue-verified-commit.md`](https://github.com/rmems/writ/blob/main/docs/workflows/safe-issue-verified-commit.md) ("Task → tested commit") and [`docs/workflows/safe-verified-commit-to-pr.md`](https://github.com/rmems/writ/blob/main/docs/workflows/safe-verified-commit-to-pr.md) ("Tested commit → PR handoff"). Both are helpers under `AGENTS.md`, not extra gates.

> [!NOTE]
> Changed since the last wiki refresh: a tracker record is optional (Linear optional, #205; tracker/checkpoint gates removed, #215); there is no exact-base reset or managed worktree directory (#199); and the old "never merge during this workflow" invariant is gone. Remote merge, ready, and update-branch are governed by GitHub and operator authorization (#197, #221).

## Pipeline

```text
Existing request, Linear task, GitHub issue, or PR (one record is enough)
        |
        v
Read the record and the source; check peer ownership and existing PRs
        |
        v
Reuse an assigned checkout/branch, or let the harness create isolation
Optional: writ worktree register  (shared lease store)
        |
        v
Failing regression first for a bug; bounded change; focused checks
Integrate compatible peer work locally; never bare-force-push
        |
        v
Independent review matched to risk, then native gates on the submitted tree:
  cargo fmt --all -- --check
  cargo clippy --workspace --all-targets -- -D warnings
  cargo test --workspace
        |
        v
Verify remote, branch, upstream; push (writ git-safe); report SHA only after the remote accepts it
        |
        v
Open or update ONE PR (writ gh-safe or host GitHub tools); link the existing task
        |
        v
Re-fetch the PR; check CI, conflicts, review feedback; hand off URL + head SHA + residuals
        |
        v
Optional: companion babysit-pr skill for interactive monitoring
```

## Rules worth knowing

- **Checkpoints:** publish a checkpoint when authorized, with honest validation. A failed or unrun check is a residual, not a reason to discard work or overstate readiness. A useful checkpoint may be a draft PR with explicit remaining work.
- **No twins:** update an existing PR instead of creating a duplicate or a GitHub issue twin. `Closes #N` only for a real GitHub issue that is fully resolved; a Linear URL is not a closing reference.
- **Stacks:** use the stack parent as base where appropriate and process bottom-up — see [Stacked PR Order Processing](Stacked-PR-Order-Processing).
- **Stop conditions:** a genuine ownership collision, a destructive or out-of-scope action, or a material unresolved design choice. Ordinary conflict repair is part of the job.
- **Merges:** not an automatic consequence of this workflow; they need operator authorization. An empty PR or empty commit is never a way to retrigger CI.
- **Owner scope:** the configured owner allowlist is enforced on writ-supervised `git`/`gh` and on `writ hook`; GitHub MCP and other transports outside writ still need explicit owner checks.

## Team-maintainer operating model

From `AGENTS.md`: scoped implementation authorizes ordinary local changes, tested commits, pushes, and reviewable PRs unless the user withholds an action, and one controller owns publication for each assignment. Each independent writer owns its checkout and branch; read-only helpers may inspect the current checkout without creating a worktree, branch, issue, or PR. A request to implement or review a PR does not by itself authorize merging it.

## Working on a fork PR

The deprecated `writ worktree create … --pr-number <n>` path still imports and verifies an exact fork PR head — see [Fork PR Head Import](Fork-PR-Head-Import).

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
