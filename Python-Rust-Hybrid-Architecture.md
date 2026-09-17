# Python/Rust Hybrid Architecture

> [!CAUTION]
> **RETIRED — historical only.** The Python/Rust hybrid was **removed in v0.2.0** (#144)
> per [ADR 0001](ADR-0001-Rust-Only-V1-Runtime). `writ` is now a **Rust-only** runtime.
> Nothing on this page describes the current tree.

What it was: a layered architecture where a Python orchestrator (`worktrees_hives`) owned discovery, partitioning, issue-to-PR and babysit policy, fix budgets, and human-readable reporting, while Rust (`wh` / `wh-core`) owned worktrees, process supervision, path sandboxing, and hard safety enforcement. The stable cross-language boundary was a CLI with JSON envelopes (schema version 1).

Why it was removed: a second control plane owning workflow, job state, or direct `git`/`gh` mutation could diverge from Rust policy — and prompt text cannot be the security boundary. Per ADR 0001, `writ` (historically `wh`) is the only authoritative runtime and mutation boundary; `SKILL.md` files are thin, platform-facing clients; and Codex `babysit-pr` is not replaced by a `writ`-owned babysit repo.

Current architecture: see [Component Boundaries & Responsibilities](Component-Boundaries-and-Responsibilities).

---

*Retired 2026-09-16 by KAI — the Python layer was removed in v0.2.0 (#144).*
