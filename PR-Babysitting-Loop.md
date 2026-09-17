# PR Babysitting Loop

Interactive PR monitoring belongs to the installed companion **`babysit-pr`** skill (OpenAI Codex ships it at [`openai/codex/.codex/skills/babysit-pr/SKILL.md`](https://github.com/openai/codex/blob/main/.codex/skills/babysit-pr/SKILL.md)): persistent PR monitoring, CI diagnosis, flaky retries, review handling, and continued polling. It is **operator guidance, not a security boundary** — `writ-core` remains the hard boundary for worktree, branch, path, process, push, runtime no-merge, auto-merge, and merge-queue controls.

> [!NOTE]
> **The old Python babysit loop is gone.** `python/src/worktrees_hives/babysit.py`
> (the `BabysitCycle`, CI taxonomy classes A/B/C, and the 3-code-fix-commit cap)
> was removed with the Python orchestration layer (#144). There is no `babysit`
> command or module in `writ`.

## What the loop does

- Watches one PR's CI checks, review threads, and mergeability.
- Diagnoses CI failures and proposes fixes in the assigned worktree (via `writ git-safe` with `--expected-branch`).
- Reports the PR as **merge-ready** (CI green, conflict-free, required checks successful, review threads resolved) — and stops there.

## What it never does

- **Never merges.** Success means *merge-ready*; a human decides whether to merge. An authorized one-shot merge remains a separate primary-agent action under the [protocol](Absolute-Safety-Guardrails#human-authorized-one-shot-merge-protocol).
- **Never enables auto-merge or a merge queue.**
- **Never merges another PR or stacked/peer branch locally.**

## Fix caps — no runtime enforcement

The old prompt-only "3 code-fix commits per babysit cycle" rule was removed with the Python layer. Unbounded fix loops are a named failure class (F2); **there is no runtime cap today**. Lease budgets are planned in [#167](https://github.com/rmems/writ/issues/167).

## Related

- [Absolute Safety Guardrails](Absolute-Safety-Guardrails) — the full prohibition list
- [Safe Subagent Prompts](Safe-Subagent-Prompts) — what a monitoring agent may and may not do
- [Stacked PR Order Processing](Stacked-PR-Order-Processing) — bottom-up stack handling

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
