# writ

![Multiple separate work lanes with unlabeled markers converging at an organized coordination board and handing off tokens](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/writ?branch=main)

A **Rust-first, provider-neutral coordination layer for parallel coding agents**. Harnesses (Cursor, Claude Code, Codex, plain `git worktree add`) spawn workers and create their checkouts; `writ` records who owns which task, branch, and checkout in a shared same-host SQLite store, lets workers declare paths and exchange intent/help/handoff messages, and supplies bounded process supervision plus local integrity helpers for `git` and `gh`.

GitHub stays the authority for source, PRs, reviews, checks, and protected-branch merges. Linear is an optional task tracker. `writ` is neither a merge tool nor a task scheduler.

| | |
|--|--|
| **Version** | 0.2.0 (`Cargo.toml`; no newer tag) |
| **Tip (main)** | [`25c86ad`](https://github.com/rmems/porukka/commit/25c86ad) (2026-10-25, [#231](https://github.com/rmems/porukka/pull/231): Linux pidfd registered with `AsyncFd::register`, tokio 1.54.1; see [Process Supervision](Process-Supervision#child-exit-detection-unix)). Other pages were last checked at `ce57005`; the only other main commit since is [#230](https://github.com/rmems/porukka/pull/230), a GitHub Actions version bump. |
| **Toolchain** | Rust 1.97.1 (`rust-toolchain.toml`) |
| **License** | Apache-2.0 |
| **Repo** | https://github.com/rmems/porukka |
| **Live wiki** | https://github.com/rmems/porukka/wiki |

> [!IMPORTANT]
> **The architecture changed since the v0.2.0 wiki (main @ `a3d0d57`).**
> - **Managed worktree lifecycle retired** (#199, RM-1711). Harnesses own checkout creation and deletion; `writ worktree register` records an existing checkout. `worktree create|remove|prune` are deprecated compatibility paths.
> - **"No runtime merge path" retired.** Local `git merge` into the assigned branch is allowed (#197), and remote `gh pr merge` / `ready` / `update-branch` are admitted for allowed owners (#221). GitHub decides remote permissions; the operator decides whether an agent may merge.
> - **Coordination state is real now:** lease store with crash recovery (#203, #202, #224), `writ status` v2 snapshot (#201), `writ watchlist` view (#200), and `writ coord` claims/messages/handoff.
> - **Tracker and checkpoint gates removed** (#215, #221). Beads integration is gone; Linear is optional (#205).
> - Python-era pages remain **retired** history (#144).

## Start here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map |
| [Introduction & Project Scope](Introduction-and-Project-Scope) | What writ does and does not do |
| [Setup and Installation](Setup-and-Installation) | Binary + optional skill |
| [Commands Reference](Commands-Reference) | Full `writ` surface, exit codes, persistence |
| [Component Boundaries & Responsibilities](Component-Boundaries-and-Responsibilities) | Harness vs writ vs GitHub, with a flow diagram |
| [Rust Worktree Management](Rust-Worktree-Management) | Checkout registration; deprecated managed lifecycle |
| [Lease Store & Crash Recovery](Lease-Store-and-Crash-Recovery) | `leases.db`, `writ lease inspect|reconcile` |
| [Coordination Claims & Handoff](Coordination-Claims-and-Handoff) | `writ coord` announce/send/ack/pause/handoff |
| [Safe Git Execution Policy](Safe-Git-Execution-Policy) | `git-safe` / `gh-safe` checks |
| [Process Supervision](Process-Supervision) | `writ supervisor run` timeout policy |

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
- [Rust Worktree Management](Rust-Worktree-Management)
- [Lease Store & Crash Recovery](Lease-Store-and-Crash-Recovery)
- [Coordination Claims & Handoff](Coordination-Claims-and-Handoff)
- [Durable Job State Tracking](Durable-Job-State-Tracking)
- [Active Job Watchlist](Active-Job-Watchlist)
- [Process Supervision](Process-Supervision)
- [V1 JSON Contract Protocol](V1-JSON-Contract-Protocol)
- [Job Discovery & Partitioning](Job-Discovery-and-Partitioning)
- [Issue to Pull Request Pipeline](Issue-to-Pull-Request-Pipeline)
- [Fork PR Head Import](Fork-PR-Head-Import)
- [PR Babysitting Loop](PR-Babysitting-Loop)
- [Stacked PR Order Processing](Stacked-PR-Order-Processing)
- [CI Monitoring](CI-Monitoring)
- [CI Classification Taxonomy](CI-Classification-Taxonomy)
- [Binary Releases](Binary-Releases)
- [Agent Skills & Integration](Agent-Skills-and-Integration)
- [Agent Attribution Logging](Agent-Attribution-Logging)
- [Safe Subagent Prompts](Safe-Subagent-Prompts)
- [Runtime Paths & Data Dirs](Runtime-Paths-and-Data-Dirs)
- [Deployment & Permissions](Deployment-and-Permissions)
- [Code Review Guidelines](Code-Review-Guidelines)
- [Rust Testing Gates](Rust-Testing-Gates)
- [Error Handling Matrix](Error-Handling-Matrix)

## Retired (kept as history)

- [Beads Session Tracking](Beads-Session-Tracking) — Beads integration removed (#221, #215)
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
Harness (Cursor / Claude Code / Codex / git)
        |  creates workers and checkouts
        v
writ worktree register  |  optional Claude Code hooks (PreToolUse, SubagentStart/Stop)
        |
        v
Rust binary: writ -> writ-core
   SQLite leases.db (leases, agents, coord_claims, coord_messages) — same host
   local integrity checks for git/gh; process supervision
        |
        v
git / gh / OS  ->  GitHub (source, PRs, reviews, checks, merges)
```

Helpers and hooks are **opt-in**. They do not recursively inspect host scripts or opaque API payloads; harness permissions and GitHub authorization remain authoritative.

---

*Last updated: 2026-10-26*

## Latest documentation refresh

- [Declared scope and ownership in status](Coordination-Claims-and-Handoff#declared-scope-and-ownership-in-status)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/writ?branch=main)
- [Repository revision reviewed](https://github.com/rmems/porukka/tree/14e11541fad7a2e79acafee4d585ee6e4dae632e)

*Wiki updates by Codex (OpenAI).*
