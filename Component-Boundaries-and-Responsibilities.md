# Component Boundaries & Responsibilities

`writ` is a **Rust workspace**. One binary owns both layers:

- **Enforcement** — git worktrees, exact-base identity, path sandboxing, process supervision/timeouts, and **hard safety enforcement** (no runtime merge path, force-with-lease only, branch verification).
- **Coordination state** *(planned, M1)* — agents, leases with path scopes, ownership, and freeze modes, in a single SQLite file derived from `git`/`gh`/disk rather than transcribed. Not implemented: today `state.rs` only *reads* `watched.json`, no writer exists, and worktree creation records no lease.
- **Agent skill (`SKILL.md`)** — portable prompts describing when and how agents call the CLI on any platform.

```text
Agent / SKILL.md
       |
       | intent and operator context
       v
Claude Code hooks (PreToolUse, WorktreeCreate, WorktreeRemove, SubagentStart/Stop)
       |
       | hook JSON on stdin; exit 2 blocks, and cannot be overridden
       v
Rust binary: writ -> writ-core
       |
       | allowlisted subprocess operations
       v
git / gh / operating system
```

## Layer table

| Layer | Responsibilities |
|---|---|
| Agent skill | Describe when to discover work, spawn subagents, and report results. The installed companion `babysit-pr` skill handles interactive PR monitoring. Prompt content is portable guidance, not a security boundary. |
| Rust core and CLI | Today: resolve sandboxed paths, supervise child processes, verify branches, and reject unsafe git/GitHub operations. Planned *(M1)*: verify worktrees it did not create, and hold lease state. |
| External tools | Runtime `git` and `gh` operations are selected and validated by Rust. A host GitHub connector may perform only the separately authorized primary-agent one-shot merge. The OS supplies filesystem and process primitives. |

**Why enforce at the hook boundary?** A tool that must be *called* to help is advisory: an agent that does not call it is unconstrained. As a `PreToolUse` hook, enforcement applies to the agent's own commands whether or not the agent cooperates, and a blocking exit cannot be overridden by another hook. Hard stops live in Rust, at the binary boundary, so a malformed prompt cannot bypass them.

## Source ownership

### Rust

Rust code lives in `crates/`:

- `crates/writ-core/` is the reusable library and source of truth for worktrees, state, process execution, paths, and safety policy.
- `crates/writ/` is the `writ` command-line adapter. It parses arguments, calls `writ-core`, emits human or JSON output, and maps policy failures to exit code 2.

Keep security boundaries in `writ-core`, not only in the CLI parser. Git must be invoked as a subprocess rather than through libgit2. New mutating commands require branch verification and path-sandbox tests.

### Agent skill

The installable `SKILL.md` owns platform-facing prompts and command guidance. It may adapt spawning instructions to a host platform, but it must preserve the same safety invariants and call the `writ`/Rust boundary for mutating work instead of bypassing it. The only exception is the primary agent's explicitly authorized one-shot merge through the host connector; that path remains unavailable to the runtime and workers.

### Retired: Python orchestration layer

The Python orchestrator (`worktrees_hives`) was removed in v0.2.0 (#144) per ADR 0001 — a second control plane owning workflow, job state, or direct `git`/`gh` mutation could diverge from Rust policy. The retired pages are kept as history: [Python Orchestrator Runtime](Python-Orchestrator-Runtime), [Python/Rust Hybrid Architecture](Python-Rust-Hybrid-Architecture), [Python-Rust Subprocess Bridge](Python-Rust-Subprocess-Bridge), [Python Testing Suite](Python-Testing-Suite).

## Enforcement layers

These guardrails are enforced at multiple layers:

1. **Agent skill (`SKILL.md`) and companion skill:** Portable operator guidance and prompt templates. Neither is a security boundary.
2. **Rust core (`writ-core`):** Hard enforcement. Rejects unsafe git/GitHub operations, including runtime merge paths, at the process boundary. Authoritative safety layer for the product runtime.
3. **Interactive host connector:** The only agent-side one-shot merge path, gated by the current human instruction and live preflight (see [Absolute Safety Guardrails](Absolute-Safety-Guardrails)); it is not exposed to workers or the unattended runtime.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
