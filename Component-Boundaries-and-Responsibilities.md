<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-component-bounds mirrored_by=Grok Build: Grok 4.5 (high) -->

# Component Boundaries & Responsibilities

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)
- [README.md](https://github.com/rmems/worktree-hive/blob/main/README.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)
- [SKILL.md](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)
- [crates/wh-core/src/worktree.rs](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs)
- [crates/wh-core/src/git_safe.rs](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)
- [python/src/worktrees_hives/issue_to_pr.py](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)
- [python/src/worktrees_hives/babysit.py](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)
</details>


The `worktrees-hives` project is architected as a Python/Rust hybrid designed to turn issues into pull requests and babysit them using isolated subagents. The system establishes clear boundaries between high-level orchestration, low-level safety enforcement, and agent guidance to ensure that automated workflows remain secure and predictable.

The core purpose of this structure is to enforce "hard safety" in Rust, preventing accidental or malicious actions (such as automated merging) that could occur if logic were solely contained in portable agent prompts or dynamic Python scripts.

Sources: [AGENTS.md:7-10](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:14-22](https://github.com/rmems/worktree-hive/blob/main/README.md)

## Architectural Overview

The project is divided into three primary layers, each with distinct responsibilities and ownership. Communication between the Python and Rust layers is handled via a versioned CLI boundary using JSON envelopes rather than a shared binary ABI.

```mermaid
flowchart TD
    Agent[Agent / SKILL.md] -- Intent & Context --> Py[Python Orchestrator]
    Py -- wh Subprocess / JSON v1 --> Rust[Rust CLI / wh-core]
    Rust -- Allowlisted Ops --> External[git / gh / OS]
```
The diagram above illustrates the command flow from agent intent down to validated system execution.
Sources: [AGENTS.md:141-155](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:24-34](https://github.com/rmems/worktree-hive/blob/main/README.md)

### Layer Responsibilities

| Layer | Primary Responsibilities | Enforcement Type |
| :--- | :--- | :--- |
| **Agent Skill** | Defines when to discover work, spawn subagents, and report results via prompts. | Soft Guidance |
| **Python Orchestrator** | Owns discovery, partitioning, stack ordering, babysit loops, and human reporting. | Soft Policy |
| **Rust Core (`wh-core`)** | Manages worktree lifecycles, sandboxed paths, and hard git/GitHub safety stops. | Hard Enforcement |
| **External Tools** | `git` and `gh` perform operations validated and invoked by Rust. | Primitives |

Sources: [AGENTS.md:157-170](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:36-46](https://github.com/rmems/worktree-hive/blob/main/README.md)

## Rust Core: Hard Safety Enforcement

The Rust layer (`wh-core`) serves as the authoritative safety boundary. It is responsible for rejecting unsafe operations regardless of the inputs received from the Python layer or the agent.

### Git and GitHub Safety
Rust enforces a strict allowlist of subcommands and flags. Specifically, it prohibits any operation that could result in an automated merge or destructive history loss.

*   **Prohibited Operations:** `gh pr merge`, `gh pr merge --auto`, GraphQL `mergePullRequest`, and REST merge endpoints are strictly blocked.
*   **Force-Push Policy:** Bare `git push --force` or `-f` is forbidden. Only `--force-with-lease` is permitted, typically for rebasing feature branches.
*   **Command Validation:** The `SafeGitCommand` and `SafeGhCommand` structs validate arguments before execution to prevent option injection or unauthorized command execution.

Sources: [crates/wh-core/src/git_safe.rs:1-80](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [AGENTS.md:13-33](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:11-25](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

### Worktree and Sandbox Management
The `WorktreeManager` in Rust ensures that all agent work is isolated within a specific directory structure: `{base}/{owner}/{repo}/{job_id}`.

```mermaid
flowchart TD
    Create[Create Worktree] --> Path[Derive & Canonicalize Path]
    Path --> Symlink[Reject Symlinks under Base]
    Symlink --> Git[Invoke 'git worktree add']
    Git --> Success[Return Worktree Path & Branch]
```
Rust prevents path traversal attacks by rejecting symlink segments under the base and validating that all paths remain within the configured sandbox.
Sources: [crates/wh-core/src/worktree.rs:43-110](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs), [crates/wh-core/src/worktree.rs:252-277](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs)

## Python Orchestrator: Policy & Orchestration

The Python layer (`worktrees_hives`) manages the high-level logic of the hive, driving the `IssueToPr` and `Babysit` workflows.

### Issue-to-PR Workflow
The `IssueToPr` class coordinates the transition from a GitHub issue to a pull request. It validates naming conventions for remotes and branches before calling the Rust `wh` binary.

*   **Branch Creation:** It ensures feature branches are created from a clean `base_branch` (e.g., `main`).
*   **Safety Markers:** Every PR created by the orchestrator must include the `<!-- worktrees-hives: never-auto-merge -->` marker in the body.
*   **Validation:** Python performs initial validation on path segments (owner, repo, job_id) to ensure they do not contain separators or traversal characters before passing them to Rust.

Sources: [python/src/worktrees_hives/issue_to_pr.py:126-150](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py), [python/src/worktrees_hives/issue_to_pr.py:195-210](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

### Babysit Cycle and Fix Budgets
The `BabysitCycle` manages pull requests after they are opened, monitoring CI status and responding to reviews.

*   **Fix Commit Cap:** Python enforces a policy limiting each PR to a maximum of **3 code-fix commits** per babysit cycle to prevent infinite agent loops.
*   **Attribution:** All comments and commits must include agent identification and the relevant pushed SHA.
*   **Stack Management:** Python handles stacked PRs by processing them from the bottom up, deferring children if the base is blocked.

Sources: [python/src/worktrees_hives/babysit.py:442-475](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [AGENTS.md:36-50](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:32-46](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## Data Flow & State Machine

The following sequence shows the interaction between components during a standard "Issue to PR" operation.

```mermaid
sequenceDiagram
    participant P as Python Orchestrator
    participant R as Rust wh-core
    participant G as Git/GitHub

    P->>P: Validate Owner/Repo Allowlist
    P->>P: Resolve Base Branch
    P->>R: wh worktree create (job_id, branch)
    R->>R: Verify Path Sandbox
    R->>G: git worktree add
    R-->>P: Success (path, branch)
    P->>G: git push --force-with-lease
    P->>G: gh pr create (with safety marker)
    G-->>P: PR URL
```
Sources: [python/src/worktrees_hives/issue_to_pr.py:155-180](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py), [crates/wh-core/src/worktree.rs:75-100](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs), [AGENTS.md:188-200](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Summary of Responsibilities

The system is designed with a "Defense in Depth" approach where multiple layers enforce identical safety rules, but only the Rust layer is considered the authoritative security boundary.

*   **Agents** follow prompts for efficiency.
*   **Python** manages the complex logic of PR stacks and commit budgets.
*   **Rust** prevents the system from ever executing a merge or escaping its filesystem sandbox.

Sources: [README.md:48-62](https://github.com/rmems/worktree-hive/blob/main/README.md), [SKILL.md:92-101](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## Related

- [Python Rust Hybrid Architecture](Python-Rust-Hybrid-Architecture)
- [Rust Worktree Management](Rust-Worktree-Management)
- [Python Orchestrator Runtime](Python-Orchestrator-Runtime)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
