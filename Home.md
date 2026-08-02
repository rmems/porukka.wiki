# worktree-hive

Multi-platform foundation for turning issues into pull requests and babysitting those PRs with isolated subagents. **Never auto-merges** — prepares PRs for a human merge decision.

| | |
|--|--|
| **Version** | 0.1.0 |
| **Tip (main)** | `bc29291` |
| **License** | See repo |
| **Repo** | https://github.com/rmems/worktree-hive |
| **Live wiki** | https://github.com/rmems/worktree-hive/wiki |
| **Cubic AI Wiki** | https://www.cubic.dev/wiki/rmems/worktree-hive |

## Attribution

- **Maintained by:** Grok Build: Grok 4.5 (high)
- **Primary outline source:** Cubic AI Wiki — exported and mirrored into this GitHub wiki
- **Package source of truth:** https://github.com/rmems/worktree-hive @ `bc29291`

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map |
| [Introduction & Project Scope](Introduction-and-Project-Scope) | Cubic `page-intro` |
| [Setup and Installation](Setup-and-Installation) | Cubic `page-setup` |
| [Allowlist & Configuration](Allowlist-and-Configuration) | Cubic `page-config` |
| [Python/Rust Hybrid Architecture](Python-Rust-Hybrid-Architecture) | Cubic `page-hybrid-arch` |
| [Component Boundaries & Responsibilities](Component-Boundaries-and-Responsibilities) | Cubic `page-component-bounds` |
| [Absolute Safety Guardrails](Absolute-Safety-Guardrails) | Cubic `page-safety-rules` |
| [Path Sandboxing & Isolation](Path-Sandboxing-and-Isolation) | Cubic `page-sandboxing` |
| [Safe Git Execution Policy](Safe-Git-Execution-Policy) | Cubic `page-git-safe` |
| [Job Discovery & Partitioning](Job-Discovery-and-Partitioning) | Cubic `page-discovery` |
| [Issue to Pull Request Pipeline](Issue-to-Pull-Request-Pipeline) | Cubic `page-issue-to-pr` |

## All pages

- [Introduction & Project Scope](Introduction-and-Project-Scope)
- [Setup and Installation](Setup-and-Installation)
- [Allowlist & Configuration](Allowlist-and-Configuration)
- [Python/Rust Hybrid Architecture](Python-Rust-Hybrid-Architecture)
- [Component Boundaries & Responsibilities](Component-Boundaries-and-Responsibilities)
- [Absolute Safety Guardrails](Absolute-Safety-Guardrails)
- [Path Sandboxing & Isolation](Path-Sandboxing-and-Isolation)
- [Safe Git Execution Policy](Safe-Git-Execution-Policy)
- [Job Discovery & Partitioning](Job-Discovery-and-Partitioning)
- [Issue to Pull Request Pipeline](Issue-to-Pull-Request-Pipeline)
- [PR Babysitting Loop](PR-Babysitting-Loop)
- [Stacked PR Order Processing](Stacked-PR-Order-Processing)
- [CI Monitoring & Taxonomy](CI-Monitoring-and-Taxonomy)
- [Rust Worktree Management](Rust-Worktree-Management)
- [Process Supervision](Process-Supervision)
- [Python Orchestrator Runtime](Python-Orchestrator-Runtime)
- [Python-Rust Subprocess Bridge](Python-Rust-Subprocess-Bridge)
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
- [Python Testing Suite](Python-Testing-Suite)
- [Error Handling Matrix](Error-Handling-Matrix)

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
Agent skill / SKILL.md
        |
        v
Python orchestrator (worktrees_hives)
        | wh subprocess + JSON envelope v1
        v
Rust CLI (wh) / wh-core  — hard safety
        |
        v
git / gh / OS
```

## Sources

- Package: https://github.com/rmems/worktree-hive @ `bc29291`
- Cubic AI Wiki: https://www.cubic.dev/wiki/rmems/worktree-hive
- Conventions: project `llm-wiki-skill` + `SCHEMA.md`
- Mirrored by: Grok Build: Grok 4.5 (high)


---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
