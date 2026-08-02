<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-safety-rules mirrored_by=Grok Build: Grok 4.5 (high) -->

# Absolute Safety Guardrails

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [SKILL.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
- [crates/wh-core/src/git_safe.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/git_safe.rs)
- [python/src/worktrees_hives/babysit.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/babysit.py)
- [python/src/worktrees_hives/issue_to_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)
</details>

# Absolute Safety Guardrails

Absolute Safety Guardrails are a set of non-negotiable rules and enforcement mechanisms within the `worktrees-hives` project designed to prevent destructive operations and ensure human oversight. These guardrails are absolute; no agent, orchestrator, or platform override is permitted to relax them. The primary objective is to turn issues into pull requests and manage those requests while ensuring that a human remains the final decision-maker for merging code into protected branches.

Sources: [AGENTS.md:12-14](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:1-5](https://github.com/rmems/worktree-hive/blob/main/README.md), [SKILL.md:14-16](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## Architecture and Enforcement Layers

The project employs a "defense in depth" strategy, enforcing safety at three distinct layers. This hybrid architecture ensures that even if a malformed prompt or a bug in the higher-level orchestration logic occurs, the system remains protected.

### Defense in Depth Model

```mermaid
flowchart TD
    A[Agent Skill layer] -->|Portable Guidance| B[Python Orchestrator]
    B -->|Policy Enforcement| C[Rust Core wh-core]
    C -->|Hard Enforcement| D[External Tools git/gh]
    
    subgraph SoftGuardrails [Soft Guardrails]
    A
    end
    
    subgraph HardGuardrails [Hard Guardrails]
    B
    C
    end
```
The diagram shows the hierarchy of enforcement where Rust serves as the authoritative boundary.

1.  **Agent Skill (`SKILL.md`):** Provides portable documentation and prompt templates. While it contains instructions for agents to follow, it is not considered a secure boundary as agents might bypass it.
2.  **Python Orchestrator (`worktrees_hives`):** Implements high-level policy enforcement via a subprocess bridge. It tracks "fix budgets," validates paths, and blocks prohibited commands before they reach the execution layer.
3.  **Rust Core (`wh-core`):** Acts as the authoritative safety layer. It provides hard enforcement by rejecting unsafe `git` and GitHub operations at the process boundary. It is responsible for path sandboxing and branch verification.

Sources: [AGENTS.md:76-85](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:13-35](https://github.com/rmems/worktree-hive/blob/main/README.md), [SKILL.md:112-121](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## Core Prohibitions

Certain operations are strictly forbidden to ensure repository integrity and human control.

### Prohibited Operations Table

| Command / Operation | Reason |
| :--- | :--- |
| `gh pr merge` | Agents are strictly forbidden from merging pull requests. |
| `gh pr merge --auto` | Auto-merge is considered a merge and is prohibited. |
| `git push --force` (bare) | Destructive operation that loses repository history. |
| `git push -f` | Short form of bare force push; strictly forbidden. |
| GraphQL `mergePullRequest` | API-based merging is prohibited. |
| REST `PUT /repos/.../merge` | REST-based merging is prohibited. |

Sources: [AGENTS.md:17-18](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [AGENTS.md:32-41](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:21-30](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

### Force-Push Restrictions
Bare force pushes are never allowed. `git push --force-with-lease` is permitted only under specific conditions:
*   Rebasing the agent's own assigned feature branch onto an updated base.
*   Fixing a force-push that failed due to a stale remote ref.
*   Explicit instruction from a human operator.

Before executing a permitted force-push, the system must verify that the current branch is the assigned worktree branch and that the remote ref matches expectations.

Sources: [AGENTS.md:43-52](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:32-42](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [crates/wh-core/src/git_safe.rs:135-141](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

## Operational Constraints

To prevent automated agents from creating excessive noise or making unauthorized changes, several operational boundaries are enforced.

### The Code-Fix Budget
Each Pull Request is limited to a maximum of **3 code-fix commits** per "babysit" cycle.
*   **Included:** Commits changing source code, tests, configuration, or behavior-affecting documentation.
*   **Excluded:** Merge commits from rebasing, CI-triggered commits (e.g., lock file updates), and PR reply comments.
*   **Cap Action:** Once the limit is reached, the agent must stop committing and report residual issues (CI failures, unresolved threads) as PR comments.
*   **Reset:** The budget only resets when a human operator starts a new babysit cycle.

Sources: [AGENTS.md:54-63](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:44-55](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [python/src/worktrees_hives/babysit.py:27-28](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

### Repository and Worktree Isolation
*   **Owner Allowlist:** Access is restricted to a configured allowlist of owners defined in the `WH_ALLOWED_OWNERS` environment variable or explicit API arguments. If the allowlist is empty, discovery and scheduling are denied by default.
*   **Path Sandboxing:** Agents must never edit files outside their assigned worktree path, typically located at `{worktree_root}/{owner}/{repo}/{job_id}`.
*   **Branch Verification:** Mutating operations must verify they are on the expected feature branch (not `main` or another agent's branch) immediately before execution.

Sources: [AGENTS.md:22-24](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [AGENTS.md:65-71](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:65-75](https://github.com/rmems/worktree-hive/blob/main/README.md), [SKILL.md:57-67](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## Technical Implementation in Rust (`wh-core`)

The Rust core implements the "Hard Enforcement" layer by inspecting command arguments before execution.

### Logic Flow for Safe Command Execution

```mermaid
flowchart TD
    A[Command Request] --> B{Subcommand on Allowlist?}
    B -- No --> C[Reject: Policy Violation]
    B -- Yes --> D{Contains Bare --force?}
    D -- Yes --> C
    D -- No --> E{Is Mutating Command?}
    E -- No --> F[Execute Command]
    E -- Yes --> G{Branch Verification Matches?}
    G -- No --> C
    G -- Yes --> F
```
The diagram illustrates how `wh-core` validates commands against allowlists and branch expectations.

Key components in `crates/wh-core/src/git_safe.rs`:
*   **`ALLOWED_GIT_SUBCOMMANDS`**: A static list including `add`, `commit`, `push`, `rebase`, etc.
*   **`ALLOWED_GH_SUBCOMMANDS`**: Includes `pr`, `issue`, `repo`, but explicitly excludes `api` to prevent raw GraphQL/REST merge calls.
*   **`SafeGitCommand::new()`**: Validates arguments, specifically rejecting bare `--force` and ensuring `git pull` uses safe strategies like `--rebase` or `--ff-only`.
*   **`SafeGhCommand::new()`**: Specifically blocks `gh pr merge`, `gh pr ready`, and `gh pr update-branch`.

Sources: [crates/wh-core/src/git_safe.rs:14-110](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [crates/wh-core/src/git_safe.rs:214-250](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

## Review and Human Oversight

The final safety guardrail is the human-in-the-loop requirement. 

### Status Reporting
When a cycle ends, agents must report:
1.  **PR Status**: Open, Ready for review, or Blocked.
2.  **Fix Count**: Number of commits used (e.g., "2/3").
3.  **Residual Issues**: Unresolved CI failures or review comments.
4.  **Attribution**: Every comment must identify the agent.

Agents must **never** claim they merged a PR. If a PR is merged, they must report "PR was merged by a human."

Sources: [AGENTS.md:73-74](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:69-75](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [REVIEW.md:7-12](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

### Summary
The Absolute Safety Guardrails create a rigid environment where AI agents can safely contribute to a codebase without the risk of accidental history destruction or unauthorized code deployment. By combining portable skill instructions with strict Python policies and authoritative Rust binary enforcement, the system ensures that all automated actions remain sandboxed and subject to final human approval.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
