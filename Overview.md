# Overview

Hub map for **writ** at main @ `ce57005` (version 0.2.0): a Rust-first, provider-neutral coordination layer for parallel coding agents. Harnesses own workers and checkouts; `writ` owns shared same-host coordination state (leases, agents, declared paths, messages, handoffs), collaboration status, bounded process supervision, and opt-in local integrity helpers.

| | |
|--|--|
| **Repo** | https://github.com/rmems/writ |
| **Package tip** | `ce57005` (version 0.2.0 in `Cargo.toml`) |
| **Toolchain** | Rust 1.97.1 (pinned in `rust-toolchain.toml`) |
| **License** | Apache-2.0 |

> [!IMPORTANT]
> Since the previous refresh (`a3d0d57`), the managed worktree lifecycle was retired in favour of harness-owned checkouts (#199), the runtime no-merge gate was replaced by "GitHub decides remote permissions" (#197, #221), and mandatory tracker/checkpoint gates were removed (#215, #221). See [Home](Home) for the full list.

## Start here

- [Home](Home) — full TOC
- [Introduction & Project Scope](Introduction-and-Project-Scope)
- [Setup and Installation](Setup-and-Installation)
- [Commands Reference](Commands-Reference)
- [Component Boundaries & Responsibilities](Component-Boundaries-and-Responsibilities)
- [Lease Store & Crash Recovery](Lease-Store-and-Crash-Recovery)
- [Coordination Claims & Handoff](Coordination-Claims-and-Handoff)
- [Safe Git Execution Policy](Safe-Git-Execution-Policy)

## Mission

Give parallel workers a shared memory and message bus that no harness provides: who owns which task, branch, and checkout; which paths each intends to touch; who is blocked on whom; and how to hand work off without losing WIP. Pauses, timeouts, and stale leases are handoff events, never permission to seize a live checkout or erase changes.

## Architecture at a glance

| Layer | Owns | Does not own |
|---|---|---|
| **Harness** (Cursor, Claude Code, Codex, `git worktree add`) | Worker spawn, checkout creation/placement/deletion, task assignment | Shared coordination state |
| **Coordination state** (`writ-core`, same-host SQLite `leases.db`) | Leases, agent registry, declared paths, overlap/help/handoff messages, status | Cross-host transport, scheduling |
| **Local integrity helpers** (`git-safe`, `gh-safe`, `supervisor`, optional hooks) | Branch identity, WIP preservation, force-with-lease-only pushes, explicit repository targeting, process containment | Remote merge permissions |
| **GitHub** | Source, PRs, reviews, checks, protected-branch merges | Local coordination |
| **Linear** (optional) | Task tracking when the operator uses it | Anything writ requires |

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
