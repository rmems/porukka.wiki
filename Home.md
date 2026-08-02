# worktree-hive

Python/Rust hybrid that turns issues into pull requests and babysits them with isolated subagents — hard safety in Rust, orchestration policy in Python, human-only merges.

| | |
|--|--|
| **Version** | 0.1.0 |
| **Tip (main)** | `bc29291` |
| **License** | Apache-2.0 |
| **Repo** | https://github.com/rmems/worktree-hive |
| **Live wiki** | https://github.com/rmems/worktree-hive/wiki |
| **Cubic wiki** | https://www.cubic.dev/wiki/rmems/worktree-hive |

## Attribution

| Source | Role |
|--------|------|
| **Grok Build: Grok 4.5 (high)** | Mirror author, hubs, link fixes, lint, publish |
| **Cubic AI Wiki** (`rmems/worktree-hive`) | Primary documentation body for all content pages |
| **Package tip `bc29291`** | Grounding commit (main @ 0.1.0) |

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map of this wiki |
| [Introduction & Project Scope](Introduction-and-Project-Scope) | Mission, hybrid layers, safety invariants |
| [Setup and Installation](Setup-and-Installation) | Rust `wh` + Python orchestrator install |
| [Absolute Safety Guardrails](Absolute-Safety-Guardrails) | Never-merge, force-push, fix budget |
| [Issue to Pull Request Pipeline](Issue-to-Pull-Request-Pipeline) | End-to-end issue → PR flow |
| [PR Babysitting Loop](PR-Babysitting-Loop) | CI/review cycles and fix caps |

## Quick start

```bash
# Rust safety core
cargo build --workspace
cargo install --path crates/wh

# Python orchestrator
python -m pip install -e './python[test]'

export WH_ALLOWED_OWNERS=rmems
wh --help
```

## All pages

### Start & setup

- [Introduction & Project Scope](Introduction-and-Project-Scope)
- [Setup and Installation](Setup-and-Installation)
- [Allowlist & Configuration](Allowlist-and-Configuration)

### Architecture & safety

- [Python/Rust Hybrid Architecture](Python-Rust-Hybrid-Architecture)
- [Component Boundaries & Responsibilities](Component-Boundaries-and-Responsibilities)
- [Absolute Safety Guardrails](Absolute-Safety-Guardrails)
- [Path Sandboxing & Isolation](Path-Sandboxing-and-Isolation)
- [Safe Git Execution Policy](Safe-Git-Execution-Policy)

### Pipelines

- [Job Discovery & Partitioning](Job-Discovery-and-Partitioning)
- [Issue to Pull Request Pipeline](Issue-to-Pull-Request-Pipeline)
- [PR Babysitting Loop](PR-Babysitting-Loop)
- [Stacked PR Order Processing](Stacked-PR-Order-Processing)
- [CI Monitoring & Taxonomy](CI-Monitoring-and-Taxonomy)

### Rust core

- [Rust Worktree Management](Rust-Worktree-Management)
- [Process Supervision](Process-Supervision)

### Python runtime

- [Python Orchestrator Runtime](Python-Orchestrator-Runtime)
- [Python-Rust Subprocess Bridge](Python-Rust-Subprocess-Bridge)
- [V1 JSON Contract Protocol](V1-JSON-Contract-Protocol)
- [Durable Job State Tracking](Durable-Job-State-Tracking)
- [Active Job Watchlist](Active-Job-Watchlist)

### Agents & ops

- [Agent Skills & Integration](Agent-Skills-and-Integration)
- [Agent Attribution Logging](Agent-Attribution-Logging)
- [Safe Subagent Prompts](Safe-Subagent-Prompts)
- [Runtime Paths & Data Dirs](Runtime-Paths-and-Data-Dirs)
- [Deployment & Permissions](Deployment-and-Permissions)
- [Beads Session Tracking](Beads-Session-Tracking)

### Quality

- [Code Review Guidelines](Code-Review-Guidelines)
- [Rust Testing Gates](Rust-Testing-Gates)
- [Python Testing Suite](Python-Testing-Suite)
- [Error Handling Matrix](Error-Handling-Matrix)



### Package sources (mirrored)

- [Package README](Package-README)
- [AGENTS.md](AGENTS)
- [SKILL.md](SKILL)
- [REVIEW.md](REVIEW)
- [CLAUDE.md](CLAUDE)
- [Package JSON Contract](Package-JSON-Contract)
- [Status Schema](Status-Schema)

## Sources

- Package source of truth: https://github.com/rmems/worktree-hive @ `bc29291`
- Cubic AI Wiki: https://www.cubic.dev/wiki/rmems/worktree-hive
- Conventions: project `llm-wiki-skill` (GitHub flat pages)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Package tip reference: `bc29291` (main @ 0.1.0)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
