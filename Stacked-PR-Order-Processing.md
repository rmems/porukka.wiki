# Stacked PR Order Processing

**Process stacked PRs from the bottom of the stack upward.** This is a non-negotiable safety rule in [`AGENTS.md`](AGENTS).

## Why bottom-up

- A fix in a base PR changes what the dependent PRs must rebase onto. Working top-down wastes cycles and can produce merge conflicts that invalidate the work below.
- **Do not run parallel writers on one stack.** One writable worker owns one assigned worktree and branch; stacked branches are sequential by definition.
- Never locally `git merge` another PR or stacked/peer branch to "catch up" — combining another job's branch is not assigned-worktree publication and is not the authorized GitHub one-shot merge. Recover your own branch by rebase or expected-upstream reconciliation instead.

## Review expectations for stacks

Reviewers should verify behavior at both the soft-policy and hard-enforcement layers, with particular attention to runtime merge prohibition, interactive merge authorization/preflight, force-push parsing, expected-branch checks, path traversal, JSON compatibility, and cross-platform path handling. See [`REVIEW.md`](REVIEW) for the full checklist.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
