<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-intro mirrored_by=Grok Build: Grok 4.5 (high) -->

# Introduction & Project Scope

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [SKILL.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
- [CLAUDE.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/CLAUDE.md)
- [crates/wh-core/src/git_safe.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/git_safe.rs)
</details>

# Introduction & Project Scope

`worktrees-hives` is a multi-platform foundation designed to automate the lifecycle of transforming software issues into pull requests (PRs) and managing those PRs through a "babysitting" process using isolated subagents. The system is built as a Python/Rust hybrid where Rust provides a high-performance, safety-critical core for git operations, while Python handles high-level orchestration, policy, and agent integration. Sources: [README.md:3-6](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:5-7](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

The project's primary objective is to provide a sandboxed environment where AI coding agents can safely contribute to repositories without the risk of destructive operations like unauthorized merges or unsafe force-pushes. It enforces a strict "human-in-the-loop" model where agents prepare work, but final merge decisions are exclusively reserved for human operators. Sources: [README.md:8-10](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:12-14](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [REVIEW.md:10-14](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

## Hybrid Architecture & Ownership

The project implements a layered architecture that divides responsibilities between an agent skill layer, a Python orchestrator, and a Rust safety core. This separation ensures that safety-sensitive mutation rules are enforced at the binary boundary, preventing bypass via malformed prompts or orchestrator bugs. Sources: [README.md:14-25](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:142-167](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### Architectural Layers

| Layer | Implementation | Primary Responsibilities |
| :--- | :--- | :--- |
| **Agent Skill** | `SKILL.md` | Portable prompts, platform guidance, and worker subagent instructions. |
| **Python Orchestrator** | `worktrees_hives` | Work discovery, partitioning, PR babysit policy, and human-readable reporting. |
| **Rust Core & CLI** | `wh-core`, `wh` | Worktree management, process supervision, path sandboxing, and hard safety enforcement. |
| **External Tools** | `git`, `gh` | Version control and GitHub primitives invoked via the Rust safety layer. |

Sources: [README.md:27-36](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:168-182](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

The communication between layers is handled through a CLI-first interface using versioned JSON envelopes, ensuring that the Python and Rust components can evolve independently without sharing an in-process ABI. Sources: [README.md:38-41](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:184-187](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### Data Flow Diagram

The following diagram illustrates the flow of a job from issue discovery to a merge-ready pull request.

```mermaid
flowchart TD
    A[Operator/Issue Source] --> B[Python Discovery]
    B --> C{Allowed Owner?}
    C -- Yes --> D[Rust Core: wh]
    C -- No --> E[Access Denied]
    D --> F[Create Isolated Worktree]
    F --> G[Spawn Worker Agent]
    G --> H[Rust: Validate Mutations]
    H --> I[Python: Open/Babysit PR]
    I --> J[Human: Final Merge Decision]
```
The flow starts with issue discovery, proceeds through sandboxed worktree creation, agent contribution, and ends with a human merge decision. Sources: [AGENTS.md:200-210](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Non-Negotiable Safety Invariants

The project scope is strictly defined by a set of hard safety stops that cannot be overridden by any agent or platform. Sources: [AGENTS.md:9-11](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:11-13](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

### Prohibited Operations

Agents are strictly forbidden from performing the following operations:
*   **No Auto-Merges:** Agents must never invoke `gh pr merge`, merge APIs, or create merge commits. Sources: [README.md:46-47](https://github.com/rmems/worktree-hive/blob/main/README.md), [SKILL.md:15-22](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)
*   **Force-Push Restrictions:** Bare `git push --force` or `-f` is prohibited. Only `--force-with-lease` is permitted for rebasing an agent's own assigned branch. Sources: [README.md:48-49](https://github.com/rmems/worktree-hive/blob/main/README.md), [SKILL.md:24-34](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)
*   **Isolation Enforcement:** Agents must never edit files outside their assigned worktree or branch. Sources: [AGENTS.md:19-20](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:46-52](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

### Code-Fix Budget
To prevent runaway agents, the system enforces a "fix-cap" during the PR babysit cycle. Sources: [AGENTS.md:52-60](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:36-44](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

*   **Limit:** Maximum of 3 code-fix commits per PR per cycle.
*   **Exclusions:** Merge commits from rebasing and review reply comments do not count toward the cap.
*   **Reporting:** Once the cap is hit, the agent stops committing and reports residual issues as PR comments.

## System Components & Tools

The project integrates several tools to manage the development lifecycle and ensure quality. Sources: [CLAUDE.md:5-10](https://github.com/rmems/worktree-hive/blob/main/CLAUDE.md), [README.md:68-80](https://github.com/rmems/worktree-hive/blob/main/README.md)

### Integrated Tooling

*   **wh / wh-core (Rust):** The authoritative safety layer. It resolves sandboxed paths and rejects unsafe git/GitHub operations at the process boundary. Sources: [AGENTS.md:179-181](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/git_safe.rs:1-10](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)
*   **Beads (bd):** The project's issue tracker. It tracks session claims, task dependencies, and knowledge (`bd remember`) locally in a Dolt DB. Sources: [CLAUDE.md:8-18](https://github.com/rmems/worktree-hive/blob/main/CLAUDE.md), [AGENTS.md:104-114](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)
*   **GitHub CLI (gh):** Used for PR status, CI check runs, and review threads, primarily via the GitHub MCP for agent reads. Sources: [AGENTS.md:27-33](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### Repository Structure

```text
.
├── AGENTS.md        # Agent roles and safety boundaries
├── REVIEW.md        # PR lifecycle and review checklist
├── SKILL.md         # Portable agent prompts and worker rules
├── crates/
│   ├── wh/          # Rust CLI adapter
│   └── wh-core/     # Safety core library (Rust)
└── python/
    └── src/         # Python orchestrator logic
```
Sources: [README.md:100-108](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:189-198](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Project Scope Summary

The `worktrees-hives` project is focused on creating a secure, scalable foundation for AI-driven software development. Its scope is limited to the **preparation** and **monitoring** of code changes within isolated worktrees. By offloading hard safety enforcement to a Rust-based core and orchestration to a flexible Python layer, the project provides a robust environment for subagents to resolve issues while ensuring human operators retain total control over the repository's main branch. Sources: [README.md:12-25](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:237-248](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
