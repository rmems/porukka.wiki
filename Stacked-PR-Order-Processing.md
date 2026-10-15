# Stacked PR Order Processing

**Handle stacked PRs from the bottom of the stack upward, and do not run parallel writers on one stack** (`README.md`; `REVIEW.md`: review and fix the bottom PR before its children, then re-evaluate the children after their base changes).

## Why bottom-up

- A fix in a base PR changes what dependent PRs build on. Working top-down wastes cycles and produces conflicts that invalidate the work below.
- Stacked branches are sequential; one writer owns each branch.
- When opening or updating a child PR, use the stack parent as its base where appropriate (`docs/workflows/safe-verified-commit-to-pr.md`).

## Integrating peer work

> [!NOTE]
> The earlier rule "never locally `git merge` another PR or stacked/peer branch" is **retired**. `AGENTS.md` now says to merge, rebase, or cherry-pick compatible peer work into the assigned branch, resolve ordinary conflicts, and use `--continue` / `--abort` / `--quit` as needed. `git merge` was allowlisted in #197.

Writ's local merge helpers still refuse dirty-tree integration (`MERGE_BLOCKED`): commit or stash your own WIP first. Overlapping filenames across branches are a coordination signal — identify the owner, agree on a split or handoff, and pick one integration owner ([Coordination Claims and Handoff](Coordination-Claims-and-Handoff)).

## Review expectations

See [`REVIEW.md`](REVIEW) for the current checklist.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
