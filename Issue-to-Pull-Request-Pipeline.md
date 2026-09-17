# Issue to Pull Request Pipeline

The current operator pipeline: **Safe Issue → Verified Commit → PR handoff**. Documented in the portable worker contracts [`docs/workflows/safe-issue-verified-commit.md`](https://github.com/rmems/writ/blob/main/docs/workflows/safe-issue-verified-commit.md) ([#84](https://github.com/rmems/writ/issues/84), isolation [#6](https://github.com/rmems/writ/issues/6)) and [`docs/workflows/safe-verified-commit-to-pr.md`](https://github.com/rmems/writ/blob/main/docs/workflows/safe-verified-commit-to-pr.md) ([#8](https://github.com/rmems/writ/issues/8)).

## Pipeline

```text
Issue (GitHub, found via host tools / MCP)
        |
        v
Isolate: writ worktree create --repo <base> --start-point <ref> --schema-version 2
         owner repo job-id branch
   (exact-base: never from a dirty ambient HEAD; ambiguous refs fail closed)
        |
        v
Implement in the assigned worktree only
        |
        v
Run README gates: cargo fmt --check, clippy -D warnings, cargo test --workspace
        |
        v
Commit, push (via writ git-safe with --expected-branch), open/update PR (writ gh-safe)
        |
        v
Hand off URL + SHA. Never merge during this workflow.
        |
        v
Optional: installed companion babysit-pr skill watches the PR to merge-ready
        |
        v
Human decides whether to merge
```

A never-merge invariant governs the whole pipeline: the runtime rejects `git merge`, `gh pr merge`, auto-merge, and merge-queue operations. Interactive monitoring belongs to the installed companion `babysit-pr` skill; it is operator guidance, not a security boundary — Rust `writ-core` is the hard boundary for worktree, branch, path, process, push, runtime no-merge, auto-merge, and merge-queue controls.

## Team-maintainer operating model

An explicit user request to implement scoped work authorizes the assigned worker to create the scoped branch/worktree, edit code, commit, make the first push, and create the PR without repeated confirmation. That authority **never** authorizes a merge, auto-merge, merge queue, destructive action, or work outside the assigned scope.

- **Isolation:** one writable worker owns one assigned worktree and branch. Never allow multiple writers to share one worktree.
- **Review:** after the first tested implementation, one independent review matched to the risk, before final publication.
- **Handoff:** commit, push, and PR handoff are expected outcomes of authorized implementation.

## Working on a fork PR

`writ worktree create … --pr-number <n>` imports and verifies the exact fork PR head through `writ-core` before any worktree mutation. See [Fork PR Head Import](Fork-PR-Head-Import).

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
