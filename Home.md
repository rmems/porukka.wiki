# writ

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/writ?branch=main)

A Rust safety core for coding-agent fleets: isolated git worktrees, `git`/`gh` mutation allowlists, path sandboxing, process containment, and **no runtime merge path at all**.

Workers run in one worktree each. The portable [`SKILL.md`](SKILL) tells an agent host how to spawn them. The installed companion `babysit-pr` skill can watch a pull request until it is merge-ready. **A human still merges** — `writ` exposes no merge path, auto-merge, or merge queue.

| | |
|--|--|
| **Version** | 0.2.0 |
| **Tip (main)** | `a3d0d57` |
| **License** | Apache-2.0 |
| **Repo** | https://github.com/rmems/writ |
| **Live wiki** | https://github.com/rmems/writ/wiki |

> [!IMPORTANT]
> **Renamed and re-architected since this wiki froze.** The project was previously
> named `worktree-hive` / `worktrees-hives` with a `wh` binary and a Python
> orchestration layer. The rename to `writ` (#145) and the removal of the Python
> layer (#144) both landed; v1 is **Rust-only** per
> [ADR 0001](ADR-0001-Rust-Only-V1-Runtime). Python-era pages below are marked
> **retired** and kept only as history.

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map |
| [Introduction & Project Scope](Introduction-and-Project-Scope) | What writ is and is not |
| [Setup and Installation](Setup-and-Installation) | Binary + skill install |
| [Commands Reference](Commands-Reference) | `writ status|jobs|git-safe|gh-safe|supervisor|worktree|hook|install` |
| [Component Boundaries & Responsibilities](Component-Boundaries-and-Responsibilities) | Enforcement vs coordination layers |
| [Absolute Safety Guardrails](Absolute-Safety-Guardrails) | Non-negotiable rules + merge protocol |
| [Path Sandboxing & Isolation](Path-Sandboxing-and-Isolation) | Worktree root, segment validation |
| [Safe Git Execution Policy](Safe-Git-Execution-Policy) | `git-safe` / `gh-safe` allowlists |
| [Hook Dispatcher (Phase 1)](Hook-Dispatcher-Phase-1) | `writ hook` / `writ install` admission control |
| [Rust Worktree Management](Rust-Worktree-Management) | Exact-base create, start-point refs, fork PR import |
| [Process Supervision](Process-Supervision) | `writ supervisor run --timeout` |
| [V1 JSON Contract Protocol](V1-JSON-Contract-Protocol) | `--json` envelope schema |

## All pages

- [Introduction & Project Scope](Introduction-and-Project-Scope)
- [Setup and Installation](Setup-and-Installation)
- [Skill Install (clone & symlink)](Skill-Install)
- [Commands Reference](Commands-Reference)
- [Allowlist & Configuration](Allowlist-and-Configuration)
- [Component Boundaries & Responsibilities](Component-Boundaries-and-Responsibilities)
- [Absolute Safety Guardrails](Absolute-Safety-Guardrails)
- [ADR 0001: Rust-only v1 runtime](ADR-0001-Rust-Only-V1-Runtime)
- [Path Sandboxing & Isolation](Path-Sandboxing-and-Isolation)
- [Safe Git Execution Policy](Safe-Git-Execution-Policy)
- [Hook Dispatcher (Phase 1)](Hook-Dispatcher-Phase-1)
- [Job Discovery & Partitioning](Job-Discovery-and-Partitioning)
- [Issue to Pull Request Pipeline](Issue-to-Pull-Request-Pipeline)
- [Fork PR Head Import](Fork-PR-Head-Import)
- [PR Babysitting Loop](PR-Babysitting-Loop)
- [Stacked PR Order Processing](Stacked-PR-Order-Processing)
- [CI Monitoring](CI-Monitoring)
- [Binary Releases](Binary-Releases)
- [Rust Worktree Management](Rust-Worktree-Management)
- [Process Supervision](Process-Supervision)
- [V1 JSON Contract Protocol](V1-JSON-Contract-Protocol)
- [Durable Job State Tracking](Durable-Job-State-Tracking)
- [Active Job Watchlist](Active-Job-Watchlist)
- [Agent Skills & Integration](Agent-Skills-and-Integration)
- [Agent Attribution Logging](Agent-Attribution-Logging)
- [Safe Subagent Prompts](Safe-Subagent-Prompts)
- [Runtime Paths & Data Dirs](Runtime-Paths-and-Data-Dirs)
- [Deployment & Permissions](Deployment-and-Permissions)
- [Beads Session Tracking](Beads-Session-Tracking)
- [Code Review Guidelines](Code-Review-Guidelines)
- [Rust Testing Gates](Rust-Testing-Gates)
- [Error Handling Matrix](Error-Handling-Matrix)

## Retired (Python era — kept as history)

- [Python Orchestrator Runtime](Python-Orchestrator-Runtime) — removed in v0.2.0 (#144)
- [Python/Rust Hybrid Architecture](Python-Rust-Hybrid-Architecture) — removed in v0.2.0 (#144)
- [Python-Rust Subprocess Bridge](Python-Rust-Subprocess-Bridge) — removed in v0.2.0 (#144)
- [Python Testing Suite](Python-Testing-Suite) — removed in v0.2.0 (#144)

## Package & source mirrors

- [Package README](Package-README)
- [Package JSON Contract](Package-JSON-Contract)
- [Status Schema](Status-Schema)
- [AGENTS](AGENTS)
- [REVIEW](REVIEW)
- [SKILL](SKILL)
- [CLAUDE](CLAUDE)

## Quick architecture

```text
Agent host (loads SKILL.md)
        |
        | intent and operator context
        v
Claude Code hooks (PreToolUse, WorktreeCreate, WorktreeRemove)  — Phase 1
        |
        | hook JSON on stdin; exit 2 blocks
        v
Rust binary: writ -> writ-core  — hard safety boundary
        |
        | allowlisted subprocess operations
        v
git / gh / OS
```

Until the M1 hooks land in every flow, enforcement applies only to commands routed
through `writ` deliberately — it is **opt-in, not unbypassable**. See
[Hook Dispatcher (Phase 1)](Hook-Dispatcher-Phase-1).

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
