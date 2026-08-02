<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-git-safe mirrored_by=Grok Build: Grok 4.5 (high) -->

# Safe Git Execution Policy

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/wh-core/src/git\_safe.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/git_safe.rs)
- [crates/wh-core/src/supervisor.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/supervisor.rs)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
- [SKILL.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
- [crates/wh/src/main.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh/src/main.rs)
</details>

# Safe Git Execution Policy

The **Safe Git Execution Policy** is a core security framework within `worktrees-hives` designed to prevent destructive or unauthorized version control operations by automated agents. It acts as a hard safety boundary that enforces non-negotiable rules, such as prohibiting automated merges and restricting force-pushes to safer alternatives. This policy ensures that while agents can propose changes through pull requests, the final authority over the repository state remains with human operators.

Sources: [README.md:3-5](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:10-15](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/git\_safe.rs:1-10](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

## Architecture and Enforcement Layers

Safety is enforced through a multi-layered defense-in-depth strategy. While agent instructions and Python-level checks provide initial guidance, the Rust core provides the authoritative, hard enforcement layer at the process boundary.

```mermaid
flowchart TD
    A[Agent Skill / SKILL.md] -->|Soft Guidance| B[Python Orchestrator]
    B -->|Policy Checks| C[Rust Core / wh-core]
    C -->|Hard Enforcement| D[git / gh / OS]
    
    subgraph Hard_Boundary [Binary Boundary]
    C
    end
```
*This diagram illustrates the flow of intent from the agent through the enforcement layers to the final tool execution.*

1.  **Agent Skill (`SKILL.md`):** Contains portable prompts and instructions for agents. It is the first layer of defense but is not considered a security boundary.
2.  **Python Orchestrator:** Implements high-level policies such as the three-code-fix-commit budget and owner allowlists.
3.  **Rust Core (`wh-core`):** Rejects unsafe operations at the process boundary. It validates every argument vector before spawning a child process.

Sources: [AGENTS.md:158-175](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:18-35](https://github.com/rmems/worktree-hive/blob/main/README.md)

## Core Safety Invariants

The project adheres to several absolute rules that no agent or platform override can relax.

### Forbidden Operations
*   **No Automated Merges:** Automated tools are strictly prohibited from merging pull requests. This includes `gh pr merge`, REST/GraphQL merge endpoints, and local `git merge` commands.
*   **No Bare Force Pushes:** Commands like `git push --force` or `git push -f` are blocked because they are destructive. Only `--force-with-lease` is permitted for rebasing an agent's own branch.
*   **No Out-of-Bounds Edits:** Agents are restricted to their assigned worktree and feature branch.

Sources: [AGENTS.md:13-25](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:13-28](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [crates/wh-core/src/git\_safe.rs:8-10](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

### Policy Implementation in Rust
The `SafeGitCommand` and `SafeGhCommand` structures in `wh-core` encapsulate the validation logic.

| Mechanism | Description | Source |
| :--- | :--- | :--- |
| **Subcommand Allowlist** | Only specific git subcommands (e.g., `add`, `commit`, `push`) are permitted. | [git\_safe.rs:16-45](https://github.com/rmems/worktree-hive/blob/main/git_safe.rs) |
| **Flag Blacklist** | Dangerous flags like `--force`, `--mirror`, or `--auto` (for gh) are explicitly blocked. | [git\_safe.rs:114-150](https://github.com/rmems/worktree-hive/blob/main/git_safe.rs) |
| **Branch Verification** | Mutating commands must verify they are operating on the expected feature branch. | [git\_safe.rs:198-212](https://github.com/rmems/worktree-hive/blob/main/git_safe.rs) |
| **Wrapper Rejection** | Shells (`sh`, `bash`) and interpreters (`python`, `perl`) are blocked to prevent policy bypass via script injection. | [supervisor.rs:384-415](https://github.com/rmems/worktree-hive/blob/main/supervisor.rs) |

## Git Command Validation Logic

When a command is submitted for execution, the `SafeGitCommand::new()` constructor performs a series of structural checks.

```mermaid
flowchart TD
    Start[Command Received] --> Empty{Is Empty?}
    Empty -- Yes --> Fail[Policy Violation]
    Empty -- No --> Merge{Is 'merge'?}
    Merge -- Yes --> Fail
    Merge -- No --> Allowlist{In Allowlist?}
    Allowlist -- No --> Fail
    Allowlist -- Yes --> ForceCheck{Bare --force?}
    ForceCheck -- Yes --> Fail
    ForceCheck -- No --> BranchVerify{Mutating?}
    BranchVerify -- Yes --> CheckBranch[Verify current branch == expected]
    CheckBranch -- Match --> Success[Command Validated]
    CheckBranch -- Mismatch --> Fail
    BranchVerify -- No --> Success
```
*The flow of validation for a git command, ensuring subcommands and flags meet safety criteria before execution.*

Sources: [crates/wh-core/src/git\_safe.rs:96-196](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

### Mutating Commands and Branch Integrity
Mutating commands (listed in `MUTATING_SUBCOMMANDS`) require an `expected_branch` parameter. Before execution, the system resolves the current branch via `rev-parse --abbrev-ref HEAD` and compares it to the expected value to prevent agents from accidentally modifying the wrong branch (e.g., `main`).

Sources: [crates/wh-core/src/git\_safe.rs:48-70](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [crates/wh-core/src/git\_safe.rs:198-212](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

## GitHub CLI (gh) Safety

The `SafeGhCommand` structure applies similar restrictions to the GitHub CLI. It specifically prevents automated merging and unauthorized API access.

### Blocked GitHub Operations
*   **Subcommands:** `gh pr merge`, `gh pr ready`, and `gh pr update-branch` are blocked.
*   **Flags:** `--merge`, `--squash`, `--rebase`, `--auto`, and `--admin` are forbidden in any `gh` context.
*   **API Access:** The `gh api` subcommand is intentionally excluded from the allowlist to prevent agents from bypassing safety rules via direct REST or GraphQL calls to merge endpoints.

Sources: [crates/wh-core/src/git\_safe.rs:77-91](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [crates/wh-core/src/git\_safe.rs:240-276](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

## Supervisor and Process Execution

The `Supervisor` struct manages the actual spawning of these validated commands, adding operational constraints like timeouts and concurrency limits.

```mermaid
sequenceDiagram
    participant P as Python/Caller
    participant S as Supervisor
    participant V as git_safe Validator
    participant C as Child Process

    P->>S: run(program, args, timeout, options)
    S->>V: prepare_supervised_command()
    V-->>S: Validated Command / BranchCheck
    S->>S: Acquire Concurrency Permit
    Note over S: Critical TOCTOU Window Check
    S->>V: verify_branch(repo, expected)
    V-->>S: Ok
    S->>C: spawn()
    C-->>S: Output / Exit Code
    S-->>P: SupervisedOutput (JSON)
```
*The sequence of execution within the Supervisor, highlighting the branch verification occurring after a permit is acquired to minimize time-of-check/time-of-use risks.*

### Failure Classification
Policy violations and execution failures are mapped to structured error codes returned in a JSON envelope.

| Error Code | Meaning |
| :--- | :--- |
| `BARE_FORCE_PUSH` | Attempted to use `--force` or `-f`. |
| `MERGE_BLOCKED` | Attempted an automated merge command. |
| `SUBCOMMAND_NOT_ALLOWED` | Command is not in the allowlist or is a blocked wrapper (e.g., `sh`). |
| `BRANCH_MISMATCH` | Current branch does not match the job's assigned branch. |

Sources: [crates/wh-core/src/supervisor.rs:32-60](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/supervisor.rs), [crates/wh/src/main.rs:120-125](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs)

## Conclusion
The Safe Git Execution Policy is the "hard safety core" of the Worktree Hive. By moving safety enforcement from soft prompt guidance into a compiled Rust library that validates subprocess arguments, the system ensures that critical repository invariants—primarily the prohibition of automated merges—cannot be bypassed by malformed AI intents or application-level bugs.

Sources: [AGENTS.md:173-175](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:54-57](https://github.com/rmems/worktree-hive/blob/main/README.md)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
