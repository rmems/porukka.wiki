# Agent Skills & Integration

The **agent skill** (`SKILL.md`, mirrored as [SKILL](SKILL)) is portable procedure for the `writ` Rust coordination core: discovering a Linear task, GitHub issue, or existing PR; spawning worker subagents; integrating peer work into an assigned branch; running Task → tested commit → PR handoff; formatting attributed replies; and handing a PR to `babysit-pr`. It is **guidance, not a security boundary**, and must not broaden or relax [`AGENTS.md`](AGENTS).

## The two skills

| Skill | Role |
|---|---|
| **`writ`** ([SKILL](SKILL)) | Fleet procedure: reuse or register checkouts, spawn workers, coordinate overlap, issue → PR, attribution, CI classification |
| **`babysit-pr`** (installed companion) | Single-PR interactive monitoring in the current checkout: CI, reviews, threads, merge-ready report ([PR Babysitting Loop](PR-Babysitting-Loop)) |

Neither treats readiness as authorization to merge.

## Installing the writ skill

Optional — no tracker install, exact-base reset, or writ binary is a prerequisite for working with the host's authorized tools. See [Skill Install (clone & symlink)](Skill-Install) and [Setup and Installation](Setup-and-Installation). `scripts/install-skill.sh` links the skill directory into `~/.agents/skills/writ` and refuses to clobber a non-symlink without `--force`.

## What the skill covers

| Section | Points to |
|---|---|
| Collaboration policy | `AGENTS.md`; harness-owned checkouts, `writ worktree register` when using the lease store |
| Validation and publication | Native gates before readiness; checkpoints are not readiness |
| Reply attribution | `writ attribution format` — [Agent Attribution Logging](Agent-Attribution-Logging) |
| Collaboration watchlist | `writ watchlist` — [Active Job Watchlist](Active-Job-Watchlist) |
| CI taxonomy | `writ ci classify` — [CI Classification Taxonomy](CI-Classification-Taxonomy) |
| Worker prompt template | [Safe Subagent Prompts](Safe-Subagent-Prompts) |
| Timeouts and hang recovery | `writ supervisor run` — [Process Supervision](Process-Supervision) |
| Optional helpers | Registration/status, supervision, git/gh helpers; host-native tools remain valid |

## Enforcement routing

- `writ` helpers (`git-safe`, `gh-safe`, `supervisor`, `hook`) enforce local integrity and repository-target checks in Rust ([Absolute Safety Guardrails](Absolute-Safety-Guardrails#what-rust-enforces-when-its-helpers-are-used)).
- Registration, wrappers, hooks, attribution, and companion monitoring are helpers, not mandatory task-entry gates. Scripts and opaque API payloads are not recursively inspected.
- GitHub owns remote permissions. The former "one-shot merge protocol" and primary-agent-only merge path were removed (#197).

## Related planning

- Product epic: [#1](https://github.com/rmems/writ/issues/1)
- Hook enforcement phase: [#124](https://github.com/rmems/writ/issues/124) (burn-in still unverified, #227)
- Advisory change-growth budgets: [#167](https://github.com/rmems/writ/issues/167)

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
