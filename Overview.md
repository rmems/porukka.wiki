# Overview

Hub map for **writ** v0.2.0: a Rust safety core for coding-agent fleets — isolated git worktrees, `git`/`gh` mutation allowlists, path sandboxing, process containment, and **no runtime merge path at all**. Never auto-merges.

| | |
|--|--|
| **Repo** | https://github.com/rmems/writ |
| **Package tip** | `a3d0d57` (v0.2.0) |
| **Toolchain** | Rust 1.97.1 (pinned in `rust-toolchain.toml`) |
| **License** | Apache-2.0 |

> [!IMPORTANT]
> **Renamed and re-architected.** The project was previously `worktree-hive` (binary `wh`)
> with a Python orchestration layer. The rename to `writ` (#145) and removal of the
> Python layer (#144) landed in v0.2.0; v1 is **Rust-only** per
> [ADR 0001](ADR-0001-Rust-Only-V1-Runtime). Python-era pages are kept under
> [Retired](#retired-python-era--kept-as-history) and marked as history.

## Start here

- [Home](Home) — full TOC
- [Introduction & Project Scope](Introduction-and-Project-Scope)
- [Setup and Installation](Setup-and-Installation)
- [Commands Reference](Commands-Reference)
- [Allowlist & Configuration](Allowlist-and-Configuration)
- [Component Boundaries & Responsibilities](Component-Boundaries-and-Responsibilities)
- [Absolute Safety Guardrails](Absolute-Safety-Guardrails)
- [Path Sandboxing & Isolation](Path-Sandboxing-and-Isolation)
- [Safe Git Execution Policy](Safe-Git-Execution-Policy)

## Mission

Rust-only enforcement: one binary (`writ` over `writ-core`) admits writes to isolated worktrees and rejects unsafe git/GitHub operations at the process boundary. Coordination (issue → worktree → PR → merge-ready) is host procedure in `SKILL.md`, enforced only where commands are routed through `writ`. A human still merges — the runtime exposes no merge path, auto-merge, or merge queue.

## Architecture at a glance

| Layer | Owns | Does not own |
|---|---|---|
| **Agent skill (`SKILL.md`)** | Portable procedure: discover, spawn workers, issue → PR, never merge | Policy enforcement |
| **Rust core (`writ-core`) + CLI (`writ`)** | Exact-base worktrees, path sandbox, git/gh allowlists, process supervision, no-merge hard stops | Which agent does what |
| **Hook dispatcher (Phase 1)** | `PreToolUse` / `WorktreeCreate` / `WorktreeRemove` admission into the same Rust boundary; exit 2 blocks | Unbypassable enforcement in all flows (planned M1) |
| **git, gh, OS** | Version control, GitHub, process primitives | Policy |

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
