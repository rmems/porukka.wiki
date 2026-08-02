<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-agent-skills mirrored_by=Grok Build: Grok 4.5 (high) -->

# Agent Skills & Integration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [SKILL.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
- [python/src/worktrees_hives/babysit.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/babysit.py)
- [python/src/worktrees_hives/issue_to_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)
</details>

# Agent Skills & Integration

## Introduction
Agent Skills & Integration defines the standard interface and behavioral constraints for AI coding agents participating in the `worktrees-hives` ecosystem. The system is designed as a Python/Rust hybrid where agents utilize portable prompts (skills) to interact with a Python orchestration layer, which in turn leverages a Rust safety core to perform git and GitHub operations.

The primary purpose of this integration is to automate the lifecycle of turning issues into pull requests and "babysitting" those pull requests through CI and review cycles. This is achieved through isolated worktrees and strict non-negotiable safety guardrails that prevent destructive actions or unauthorized merges.

Sources: [README.md:3-10](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:5-9](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:3-8](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## Hybrid Architecture & Data Flow
The integration is structured across three primary layers, each with specific ownership and responsibilities. This split ensures that while high-level policy can iterate rapidly in Python, critical safety invariants are enforced at the binary boundary in Rust.

### System Hierarchy
```mermaid
flowchart TD
    subgraph AgentLayer [Agent Layer]
        Skill[SKILL.md / Prompts]
    end
    
    subgraph Orchestration [Python Orchestrator]
        Orch[worktrees_hives package]
        Policy[Fix Budget / Discovery]
    end
    
    subgraph SafetyCore [Rust Core]
        CLI[wh CLI]
        Core[wh-core library]
    end

    Skill -->|CLI Calls + JSON| Orch
    Orch -->|Subprocess Calls| CLI
    CLI --> Core
    Core -->|Validated Ops| Git[git / gh / OS]
```
The diagram above shows the vertical integration from the agent's intent down to the physical execution of git commands.
Sources: [README.md:14-30](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:118-135](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### Data Flow Logic
1.  **Work Discovery:** Python identifies eligible work based on an owner allowlist.
2.  **Job Allocation:** Rust allocates an isolated path: `{base}/{owner}/{repo}/{job_id}`.
3.  **Execution:** A worker agent performs changes strictly within that assigned worktree.
4.  **Mutation Validation:** Rust validates all `git` or `gh` calls against a safety allowlist.
5.  **Lifecycle Management:** Python manages the PR state, applying the code-fix budget and handling stacked PRs.

Sources: [AGENTS.md:162-171](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/issue_to_pr.py:202-218](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

## Safety Guardrails
All agents and integration modules must adhere to "Non-negotiable Safety" rules. These are enforced by the Rust core, Python orchestrator, and the Agent Skill layer itself.

### Prohibited Operations (Deny-list)
| Command / Operation | Reason |
| :--- | :--- |
| `gh pr merge` | Agents never merge PRs; humans must merge. |
| `gh pr merge --auto` | Auto-merge is still a merge. |
| `git push --force` | Destructive; loses history. |
| GraphQL `mergePullRequest` | API merges are prohibited. |
| `git merge` | Direct merge commit creation in worktrees is blocked. |

Sources: [AGENTS.md:13-35](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:13-25](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [python/src/worktrees_hives/issue_to_pr.py:126-155](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

### Permitted Force-Pushing
The use of `git push --force-with-lease` is restricted to three specific scenarios:
1.  Rebasing the agent's own feature branch onto an updated base.
2.  Fixing a failed push due to a stale remote ref.
3.  Direct operator instructions.

Before executing, agents must verify they are on the assigned branch and that the remote ref matches expectations.
Sources: [AGENTS.md:37-47](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:27-37](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## The Babysit Cycle
The "Babysit" module automates the monitoring of PR health, CI status, and review thread resolution.

### Fix-Cap Semantics
Agents are limited to a maximum of **3 code-fix commits** per PR per babysit cycle.
*   **Counts:** Commits changing source code, tests, or config.
*   **Does Not Count:** Merge commits from rebasing, CI-triggered commits (e.g., lock file updates), or review replies.
*   **At Cap:** The agent stops committing, reports residual issues as PR comments, and continues monitoring CI/reviews without pushing code.

Sources: [AGENTS.md:49-61](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:39-51](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [python/src/worktrees_hives/babysit.py:27-28](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

### Lifecycle State Machine
```mermaid
stateDiagram-v2
    [*] --> PendingCI
    PendingCI --> CiFailed: Check Fails
    CiFailed --> ChangesRequested: Agent Fixes
    ChangesRequested --> UnresolvedThreads: Reply Needed
    UnresolvedThreads --> Healthy: All Resolved
    Healthy --> [*]: Merge-Ready Report
    
    CiFailed --> Blocked: Fix Cap Hit
    UnresolvedThreads --> Blocked: Fix Cap Hit
```
The diagram represents the high-level PR health states managed during a babysit cycle.
Sources: [python/src/worktrees_hives/babysit.py:64-80](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [REVIEW.md:7-13](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

## Pre-edit Isolation Checklist
Before any code modification, the integration must verify environmental isolation:
1.  **Worktree Isolation:** `pwd` must be inside `{worktree_root}/{owner}/{repo}/{job_id}`.
2.  **Branch Correctness:** `git branch --show-current` must match the assigned feature branch.
3.  **Clean State:** `git status` must show no uncommitted changes.
4.  **Remote Alignment:** Confirmation that the branch tracks the expected remote via `git fetch`.
5.  **No Cross-boundary Edits:** No modifications allowed to files outside the worktree (e.g., via `../` paths).

Sources: [AGENTS.md:63-75](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:53-65](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## Integration Templates
### Worker Prompt Template
When spawning a subagent, the orchestrator includes a specific safety block:
```text
SAFETY RULES (non-negotiable):
- NEVER merge a PR or invoke any merge API/CLI
- NEVER use bare `git push --force` or `git push -f`
- `git push --force-with-lease` is allowed only for rebasing your own branch
- NEVER edit files outside your assigned worktree
- NEVER commit more than 3 code-fix commits per babysit cycle
```
Sources: [SKILL.md:78-87](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

### Attribution and Reporting
Every PR comment and commit message generated by an agent must include:
*   **Agent Identification:** (e.g., "Grok Build agent").
*   **Action Traceability:** Pushed commit SHAs (e.g., "fixed in abc1234").
*   **Final Status:** Report as "Open," "Ready for review," or "Blocked."

Sources: [AGENTS.md:77-84](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [REVIEW.md:109-114](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md), [python/src/worktrees_hives/babysit.py:349-355](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Summary
Agent Skills & Integration in `worktrees-hives` provides a robust framework for autonomous coding tasks while maintaining human control over the final merge. By combining soft prompt instructions with hard binary enforcement in Rust, the system ensures that agents remain isolated within their worktrees and operate within a strict 3-commit fix budget per cycle. This structure allows for reliable, multi-platform agent orchestration without risking repository integrity.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
