<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-env-deployment mirrored_by=Grok Build: Grok 4.5 (high) -->

# Deployment & Permissions

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [README.md](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [SKILL.md](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
- [crates/wh-core/src/git_safe.rs](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/git_safe.rs)
- [crates/wh-core/src/worktree.rs](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/worktree.rs)
- [python/src/worktrees_hives/babysit.py](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/babysit.py)
- [python/src/worktrees_hives/issue_to_pr.py](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)

</details>

# Deployment & Permissions

The **worktrees-hives** project utilizes a multi-layered security and deployment architecture to transform issues into pull requests while strictly maintaining safety invariants. The system is built as a Python/Rust hybrid where Rust serves as the authoritative safety layer, enforcing hard stops for destructive or unauthorized operations, while Python manages orchestration policy.

Deployment focuses on providing isolated environments (worktrees) for coding agents, governed by a "never-merge" policy and a strict repository owner allowlist. Permissions are not managed through a traditional RBAC system but rather through hard-coded prohibitions in the Rust core and configuration-driven scopes in the Python orchestrator.

## Layered Enforcement Architecture

Safety invariants are enforced across three distinct layers to ensure defense in depth. If a malformed prompt or a bug in the Python layer attempts an unsafe operation, the Rust binary serves as the final barrier to execution.

```mermaid
flowchart TD
    A[Agent / SKILL.md] -- "Portable guidance" --> B[Python Orchestrator]
    B -- "Policy & Subprocess calls" --> C[Rust Core wh-core]
    C -- "Hard Enforcement" --> D[Git / GH CLI / OS]
    
    subgraph Layer1 [Agent Skill]
        A
    end
    
    subgraph Layer2 [Python Policy]
        B
    end
    
    subgraph Layer3 [Rust Safety Core]
        C
    end
```
The diagram shows the hierarchy of enforcement, moving from soft portable guidance to hard binary enforcement.
Sources: [AGENTS.md:126-150](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:17-43](https://github.com/rmems/worktree-hive/blob/main/README.md)

| Layer | Responsibility | Security Role |
| :--- | :--- | :--- |
| **Agent Skill** | Defines when to discover work and babysit PRs. | Portable guidance; not a security boundary. |
| **Python Orchestrator** | Discovery, partitioning, and fix-budget enforcement. | Soft policy enforcement via subprocess bridge. |
| **Rust Core** | Path sandboxing, branch verification, and CLI allowlisting. | Authoritative safety layer; hard enforcement. |

Sources: [AGENTS.md:133-145](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:65-75](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [README.md:29-37](https://github.com/rmems/worktree-hive/blob/main/README.md)

## Core Prohibitions & Permissions

The project implements a "deny-by-default" strategy for high-risk operations. Automated agents and the orchestrator are explicitly forbidden from merging code or performing destructive history modifications.

### Forbidden Operations (Deny-list)
The following commands and API calls are strictly blocked at the process boundary by the Rust core:
*   **Merges:** `gh pr merge`, `gh pr merge --auto`, `git merge`, GraphQL `mergePullRequest`, and REST `PUT /repos/.../merge` are never permitted.
*   **Force Pushes:** Bare `git push --force` or `git push -f` are forbidden. Only `git push --force-with-lease` is allowed under specific conditions (rebasing own feature branch or fixing a stale remote ref).
*   **API Access:** The `gh api` command is intentionally excluded from the allowlist to prevent agents from invoking arbitrary REST/GraphQL endpoints that could bypass merge restrictions.

Sources: [AGENTS.md:16-35](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:18-31](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [crates/wh-core/src/git_safe.rs:59-67](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [python/src/worktrees_hives/issue_to_pr.py:169-204](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

### Allowlisted Git Operations
The Rust core maintains an explicit allowlist of safe subcommands. Even within these subcommands, certain flags (like `--all` for push) are rejected to prevent modifications outside the assigned scope.

```rust
const ALLOWED_GIT_SUBCOMMANDS: &[&str] = &[
    "add", "branch", "checkout", "cherry-pick", "clean", "clone", "commit",
    "config", "diff", "fetch", "log", "ls-files", "ls-remote", "merge-base",
    "mv", "pull", "push", "rebase", "remote", "reset", "restore", "rev-parse",
    "rm", "show", "stash", "status", "switch", "tag",
];
```
Sources: [crates/wh-core/src/git_safe.rs:13-43](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

## Deployment Scoping: Owner Allowlist

Access to repositories is controlled by a configured owner allowlist rather than a built-in organization list. If this configuration is empty, the system fails closed, meaning multi-owner discovery and scheduling do nothing.

*   **Environment Variable:** `WH_ALLOWED_OWNERS` (comma-separated list of owners).
*   **Python API:** Explicit `owners=` or `allowed_owners=` arguments.

```mermaid
flowchart TD
    Start[Check Repository Owner] --> Config{Allowlist Configured?}
    Config -- No --> Deny[Fail Closed / Stop]
    Config -- Yes --> InList{Owner in Allowlist?}
    InList -- No --> Unauthorized[Raise ValueError]
    InList -- Yes --> Proceed[Allow Operation]
```
The flow shows the fail-closed mechanism for repository access.
Sources: [README.md:73-82](https://github.com/rmems/worktree-hive/blob/main/README.md), [python/src/worktrees_hives/babysit.py:46-72](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Worktree Deployment & Path Sandboxing

For every job, the system deploys an isolated Git worktree. This ensures that agents cannot interfere with one another or modify files outside their assigned context.

### Path Resolution and Sandbox Rules
1.  **Isolation:** Every job is assigned a path following the pattern: `{WH_WORKTREE_BASE}/{owner}/{repo}/{job_id}`.
2.  **Symlink Rejection:** The system rejects any path segment under the base that is a symlink to prevent sandbox escapes.
3.  **Parental Control:** The `WorktreeManager` in Rust canonicalizes the base path to handle OS aliases (like macOS `/var` vs `/private/var`) while stripping Windows UNC prefixes.

Sources: [AGENTS.md:204-210](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/worktree.rs:25-50](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs), [crates/wh-core/src/worktree.rs:334-358](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs), [python/src/worktrees_hives/issue_to_pr.py:321-340](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

### Deployment Lifecycle
```mermaid
sequenceDiagram
    participant P as Python Orchestrator
    participant R as Rust Core (wh)
    participant G as Git
    
    P->>R: worktree create (owner, repo, job_id, branch)
    R->>R: Validate Path Sandbox
    R->>R: Verify Branch Name (No leading -)
    R->>G: git branch (pre-create if missing)
    R->>G: git worktree add -- {path} {branch}
    G-->>R: Success
    R-->>P: SuccessResponse (JSON)
```
Sources: [crates/wh-core/src/worktree.rs:71-125](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs), [python/src/worktrees_hives/issue_to_pr.py:228-259](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

## Deployment Runtime Configuration

The following table summarizes the key configuration points and defaults for deploying the `wh` binary and orchestrator.

| Purpose | Default Value | Override Variable |
| :--- | :--- | :--- |
| **Worktree Root** | `~/.local/share/worktrees-hives/worktrees` | `WH_WORKTREE_BASE` |
| **State File** | `~/.local/share/worktrees-hives/watched.json` | `WH_STATE_PATH` |
| **Rust Binary Path** | `wh` (from PATH) | `WH_BIN` |
| **Allowed Owners** | Empty (Fail Closed) | `WH_ALLOWED_OWNERS` |

Sources: [AGENTS.md:204-210](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:73-82](https://github.com/rmems/worktree-hive/blob/main/README.md), [python/src/worktrees_hives/babysit.py:46-52](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Summary
Deployment in `worktrees-hives` is centered around the secure allocation of isolated worktrees, while permissions are enforced through a restrictive allowlist of Git/GH commands. The hybrid architecture ensures that security is not solely reliant on high-level orchestration but is rooted in a hard-enforcement Rust core that prevents unauthorized merges and destructive pushes.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
