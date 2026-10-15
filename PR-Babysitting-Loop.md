# PR Babysitting Loop

Interactive PR monitoring belongs to the installed companion **`babysit-pr`** skill (OpenAI Codex ships it at [`openai/codex/.codex/skills/babysit-pr/SKILL.md`](https://github.com/openai/codex/blob/main/.codex/skills/babysit-pr/SKILL.md)): single-PR monitoring in the current checkout — CI, reviews, threads, and a merge-ready report. It is portable guidance, not a security boundary. [ADR 0001](ADR-0001-Rust-Only-V1-Runtime) records that writ does not replace it.

> [!NOTE]
> **The old Python babysit loop is gone** (`babysit.py`, `BabysitCycle`, the 3-code-fix-commit cap; removed in #144). There is no `babysit` command in `writ`. The A/B/C check taxonomy itself returned in Rust as `writ ci classify` (#183).

## What the loop does

- Watches one PR's CI checks, review threads, and mergeability.
- Classifies checks with `writ --json ci classify` and follows the class rules — fix Class A/B source, one official rerun for a Class A flake, record Class C residuals ([CI Classification Taxonomy](CI-Classification-Taxonomy)).
- Fixes in-scope findings on the assigned branch (`writ git-safe` with `--expected-branch` when supervised) and replies with the real pushed SHA ([Agent Attribution Logging](Agent-Attribution-Logging)).
- Reports **merge-ready**: CI green, mergeable, reviews clean, threads resolved.

## Boundaries

- **Readiness is not authorization.** A merge-ready report does not itself authorize a merge. Remote merge, ready, and update-branch are governed by GitHub and operator authorization; writ no longer bans them (#197, #221) and no longer has a one-shot merge protocol.
- **No empty retrigger commits** and no rerun spam on pending checks.
- Local integration of compatible peer work is allowed with a clean tree (`MERGE_BLOCKED` otherwise); `gh pr checkout` and local branch deletion stay blocked.

## Fix caps

There is no runtime fix cap. Lease rows carry a crash-safe `fix_cycles` counter (`crates/writ-core/src/lease/fix_cycle.rs`) and supervisor timeouts never count toward a fix cap, but no command enforces a limit. Advisory change-growth budgets are tracked in [#167](https://github.com/rmems/writ/issues/167) (open).

## Related

- [CI Monitoring](CI-Monitoring)
- [Active Job Watchlist](Active-Job-Watchlist) — read-only per-job PR and check state
- [Stacked PR Order Processing](Stacked-PR-Order-Processing)
- [Safe Subagent Prompts](Safe-Subagent-Prompts)

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
