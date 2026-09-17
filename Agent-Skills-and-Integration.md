# Agent Skills & Integration

The **agent skill** (`SKILL.md`) is portable procedure for the `writ` Rust enforcement core: when to discover work, spawn isolated worker agents, run Safe Issue → Verified Commit then PR handoff, and apply writ safety rules (no merge, force-with-lease only, assigned worktrees). It is **guidance, not a security boundary** — hard stops live in `writ-core`.

## The two skills

| Skill | Role |
|---|---|
| **`writ`** ([SKILL](SKILL)) | Fleet procedure: isolate worktrees, spawn workers, issue → PR, never merge |
| **`babysit-pr`** (installed companion) | Single-PR interactive monitoring in the current checkout: CI, reviews, threads, merge-ready report. Not a hive orchestrator and not a merge button |

`writ` admits writes across jobs. `babysit-pr` watches one PR. Neither merges.

## Installing the writ skill

See [Skill Install (clone & symlink)](Skill-Install) and [Setup and Installation](Setup-and-Installation). The installer is idempotent, links the skill **directory**, and refuses to clobber a non-symlink without `--force`. Canonical install root: `~/.agents/skills/writ`.

## Enforcement routing

- Mutations go through `writ` (`git-safe` / `gh-safe` / `worktree` / `supervisor`), where Rust enforces the runtime boundary defined in [`AGENTS.md`](AGENTS).
- Skill instructions provide defense in depth but are not sufficient on their own.
- The separate interactive host merge path is available **only** to the primary agent after it completes the [human-authorized one-shot merge protocol](Absolute-Safety-Guardrails#human-authorized-one-shot-merge-protocol); never forward that authority to a worker.

## Related planning

- Product epic: [#1](https://github.com/rmems/writ/issues/1)
- Current phase (hook enforcement): [#124](https://github.com/rmems/writ/issues/124)
- Portable workflows: issue → commit [#84](https://github.com/rmems/writ/issues/84) / isolation [#6](https://github.com/rmems/writ/issues/6); commit → PR [#8](https://github.com/rmems/writ/issues/8)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
