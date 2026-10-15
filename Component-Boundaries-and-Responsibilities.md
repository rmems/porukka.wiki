# Component Boundaries & Responsibilities

`writ` is a **Rust workspace** with one binary (`crates/writ`) over one library (`crates/writ-core`). Per `AGENTS.md` at `ce57005`, the binary owns two layers:

- **Coordination state** — `writ worktree register|unregister|inspect|list` and `writ hook` grant and release SQLite lease rows (`leases` + `agents`) for harness-created checkouts. `writ status` / `writ jobs` read that same store. Declared paths, messages, handoffs, and ownership transfer (`writ coord`) live in the same file — no second database. `state.rs` still only *reads* the leftover `watched.json`, which is not the status authority.
- **Safety boundary** — checkout/branch identity, WIP preservation, force-with-lease-only pushes, explicit repository targeting, and process supervision/timeouts.
- **Agent skill (`SKILL.md`)** — portable prompts describing when and how agents call the CLI. Guidance, not a security boundary.

## Module flow

How the CLI entry points reach `writ-core` modules and the shared store (from `crates/writ/src/*.rs` and `crates/writ-core/src/lib.rs`):

```mermaid
flowchart LR
  H["Harness creates checkout"] --> REG["writ worktree register"]
  HK["writ hook"] --> REG
  REG --> CR["checkout: CheckoutRegistry"]
  CR --> LS["lease: LeaseStore"]
  CO["writ coord"] --> CM["coord: claims and messages"]
  CM --> LS
  LS --> DB["leases.db SQLite"]
  ST["writ status and jobs"] -->|"read only"| DB
  WL["writ watchlist"] -->|"read only"| DB
  GS["writ git-safe and gh-safe"] --> POL["git_safe policy"]
  HK --> POL
  SV["writ supervisor run"] --> POL
  POL --> SUB["git and gh subprocess"]
```

`writ hook` also writes the `agents` table on `SubagentStart` / `SubagentStop`. `writ supervisor run` additionally spawns arbitrary host commands under the [timeout policy](Process-Supervision); only direct `git`/`gh` invocations go through the policy checks.

## Responsibility split

| Layer | Owns | Does not own |
|---|---|---|
| Harness (Cursor, Claude Code, Codex, `git worktree add`) | Worker spawn, checkout creation and placement, physical cleanup, writable assignment | Shared coordination state |
| `writ` / `writ-core` | Registering existing checkouts, lease rows, agent registry, declared paths, messages, handoffs, status views, local integrity checks, bounded process execution | Task assignment, checkout placement, remote merge permission, cross-host transport |
| GitHub | Remote source, PRs, reviews, checks, repository rules, protected-branch merges | Local coordination |
| Installed companion `babysit-pr` skill | Interactive PR monitoring and feedback triage | Merge authorization |
| Linear (optional) | Task tracking for maintainers who use it | Anything writ requires |

## Optional hook boundary

Installed hooks apply the same checks to recognized host events and commands; an exit-2 rejection cannot be overridden by another hook's allow. They do not recursively inspect arbitrary scripts or opaque API payloads, and a host may use its authorized native workflow without installing them. See [Hook Dispatcher (Phase 1)](Hook-Dispatcher-Phase-1).

## Source ownership

- `crates/writ-core/` is the reusable library and source of truth for checkouts, leases, coordination, process execution, paths, and safety policy. Keep checks here, not only in the CLI parser.
- `crates/writ/` parses arguments, calls `writ-core`, emits human or JSON output, and maps policy failures to exit code 2.
- Git is invoked as a subprocess, never through libgit2.
- New local mutations need tests for their actual branch, path, and WIP risks; remote-only operations need no local branch gate.

## Retired designs

- **Managed worktree lifecycle** (writ creates/removes worktrees under `WRIT_WORKTREE_BASE`) — retired by #199 (RM-1711); commands remain as deprecated compatibility paths. See [Rust Worktree Management](Rust-Worktree-Management).
- **Runtime no-merge boundary and one-shot merge protocol** — retired by #197 and #221. See [Absolute Safety Guardrails](Absolute-Safety-Guardrails).
- **Python orchestration layer** — removed in v0.2.0 (#144): [Python Orchestrator Runtime](Python-Orchestrator-Runtime), [Python/Rust Hybrid Architecture](Python-Rust-Hybrid-Architecture), [Python-Rust Subprocess Bridge](Python-Rust-Subprocess-Bridge), [Python Testing Suite](Python-Testing-Suite).

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
