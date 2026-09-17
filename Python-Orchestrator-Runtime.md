# Python Orchestrator Runtime

> [!CAUTION]
> **RETIRED — historical only.** The Python orchestrator (`worktrees_hives`) was
> **removed in v0.2.0** (#144) per
> [ADR 0001](ADR-0001-Rust-Only-V1-Runtime): a second control plane owning workflow,
> job state, or direct `git`/`gh` mutation could diverge from Rust policy. Nothing on
> this page describes the current tree.

What it was: a Python package providing work discovery and partitioning (`discover.py`), job claiming (`claim.py`), issue-to-PR orchestration (`issue_to_pr.py`), the PR babysit loop (`babysit.py` with the CI taxonomy), fix-budget accounting (3 code-fix commits per babysit cycle), and the `WhClient` subprocess bridge to the Rust CLI.

Current equivalents:

| Old Python module | Current status |
|---|---|
| `discover.py` / `claim.py` | Removed — discovery is host GitHub/Linear tooling; isolation is `writ worktree create`. See [Job Discovery & Partitioning](Job-Discovery-and-Partitioning) |
| `issue_to_pr.py` | Removed — pipeline is host procedure. See [Issue to Pull Request Pipeline](Issue-to-Pull-Request-Pipeline) |
| `babysit.py` / `ci_taxonomy.py` | Removed — monitoring is the installed `babysit-pr` companion skill. See [PR Babysitting Loop](PR-Babysitting-Loop) |
| `watchlist.py` | Removed — state is read-only `watched.json` + Phase 1 lease skeleton. See [Durable Job State Tracking](Durable-Job-State-Tracking) |
| Fix-budget (3 commits) | Removed as a runtime rule; no runtime cap today. See [Absolute Safety Guardrails](Absolute-Safety-Guardrails) |

---

*Retired 2026-09-16 by KAI — the Python layer was removed in v0.2.0 (#144).*
