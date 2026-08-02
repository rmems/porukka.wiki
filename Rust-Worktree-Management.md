<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-rust-worktrees mirrored_by=Grok Build: Grok 4.5 (high) -->

# Rust Worktree Management

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/wh-core/src/worktree.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/worktree.rs)
- [crates/wh/src/main.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh/src/main.rs)
- [crates/wh-core/src/paths.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/paths.rs)
- [crates/wh-core/src/git_safe.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/git_safe.rs)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
</details>

# Rust Worktree Management

Rust Worktree Management within the `worktree-hive` project provides a high-performance, safety-critical foundation for managing isolated Git worktrees. This system ensures that coding agents operate within strictly partitioned environments, preventing cross-contamination between different tasks or repositories. The Rust core (`wh-core`) handles the low-level filesystem operations, Git command execution, and path validation required to maintain these isolation guarantees.

This management layer is a primary component of the project's hybrid architecture, where Rust owns "hard safety enforcement"—including path sandboxing and branch verification—while a Python orchestrator handles higher-level policy and agent glue. Sources: [README.md:12-45](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:144-165](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Core Architecture and Data Structures

The worktree management system is centered around the `WorktreeManager` struct, which handles the lifecycle of isolated Git environments. Each worktree is represented by a `Worktree` data structure that tracks its filesystem location and associated Git branch.

### Key Data Structures

| Structure | Purpose | Fields |
| :--- | :--- | :--- |
| `Worktree` | Represents a managed isolated Git environment. | `path`, `branch`, `repo_root` |
| `WorktreeManager` | Coordinates creation, listing, removal, and pruning of worktrees. | `base_path` (Optional) |

Sources: [crates/wh-core/src/worktree.rs:8-19](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs)

### Relationship Diagram

The following diagram illustrates the relationship between the `WorktreeManager`, the filesystem sandbox, and the underlying Git repository.

```mermaid
classDiagram
    class WorktreeManager {
        +base_path: PathBuf
        +new() Result
        +create(repo_root, owner, repo, job_id, branch) Result
        +list() Result
        +remove(path, force) Result
        +prune(repo_root) Result
    }
    class Worktree {
        +path: PathBuf
        +branch: String
        +repo_root: PathBuf
    }
    WorktreeManager ..> Worktree : creates
```
Sources: [crates/wh-core/src/worktree.rs:8-30](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs)

## Worktree Lifecycle Logic

The lifecycle of a worktree involves strict validation steps to ensure security and isolation. The `WorktreeManager` implements logic to prevent path traversal escapes and symlink attacks.

### Creation Process
1. **Path Derivation**: The system constructs a path in the format `{base}/{owner}/{repo}/{job_id}`.
2. **Sandbox Validation**: It rejects any path segments containing `..` or separators that would allow escaping the configured base directory.
3. **Symlink Protection**: The manager checks for symlink components under the base path to prevent planted escape links.
4. **Git Execution**: Invokes `git worktree add` with specific safety flags, ensuring the branch name does not start with a hyphen to prevent flag injection.

Sources: [crates/wh-core/src/worktree.rs:60-128](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs), [crates/wh-core/src/paths.rs:114-124](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs)

```mermaid
flowchart TD
    Start[Create Request] --> Path[Derive Sandbox Path]
    Path --> Val[Validate Segments & Symlinks]
    Val --> Branch{Branch Exists?}
    Branch -- No --> CreateB[git branch new_branch]
    Branch -- Yes --> WT[git worktree add]
    CreateB --> WT
    WT --> Success[Return Worktree Object]
    WT -- Fail --> Rollback[Delete created branch]
```
Sources: [crates/wh-core/src/worktree.rs:60-120](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs)

## Path Sandboxing and Safety Policy

Safety is enforced through a dedicated `paths` module and the `git_safe` policy layer. The system uses platform-aware path resolution to handle differences between Windows, macOS, and Linux.

### Platform-Aware Base Paths
The default base path for worktrees is resolved based on the Operating System:
* **Linux**: `$XDG_DATA_HOME/worktrees-hives/worktrees` or `~/.local/share/worktrees-hives/worktrees`.
* **macOS**: `~/Library/Application Support/worktrees-hives/worktrees`.
* **Windows**: `%APPDATA%/worktrees-hives/worktrees`.

Sources: [crates/wh-core/src/paths.rs:13-48](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs), [crates/wh-core/src/paths.rs:104-112](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs)

### Hard Safety Invariants
The Rust core enforces several non-negotiable rules for all worktree operations:
* **Never Merge**: Subcommands like `git merge` or `gh pr merge` are strictly blocked.
* **Force Push Protection**: Bare `--force` or `-f` flags are rejected; only `--force-with-lease` is permitted.
* **Branch Verification**: Mutating operations (e.g., `commit`, `push`, `rebase`) verify that the current worktree branch matches the expected job branch before execution.

Sources: [crates/wh-core/src/git_safe.rs:15-80](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [AGENTS.md:14-40](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Command Line Interface (CLI)

The `wh` binary exposes worktree management functionality through a structured CLI built with `clap`.

### Worktree Subcommands

| Command | Action | Key Arguments |
| :--- | :--- | :--- |
| `worktree create` | Creates a new isolated worktree. | `--repo`, `owner`, `repo_name`, `job_id`, `branch` |
| `worktree list` | Lists all active hive worktrees. | N/A |
| `worktree remove` | Deletes a worktree and cleans parents. | `path`, `--force` |
| `worktree prune` | Cleans stale Git metadata. | `--repo` |

Sources: [crates/wh/src/main.rs:77-101](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs)

### Execution Example
```rust
// crates/wh/src/main.rs:133-145
WorktreeAction::Create {
    repo,
    owner,
    repo_name,
    job_id,
    branch,
} => {
    let manager = WorktreeManager::new()?;
    let wt = manager.create(&repo, &owner, &repo_name, &job_id, &branch)?;
    // Returns JSON or human output
}
```
Sources: [crates/wh/src/main.rs:133-145](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs)

## Conclusion
Rust Worktree Management serves as the security boundary for the `worktree-hive` project. By centralizing filesystem mutation and Git execution within a safety-focused Rust library, the project ensures that high-level orchestration policy (handled by Python) cannot accidentally bypass critical isolation rules. This architecture provides developers and agents with a stable, sandboxed environment for automated code modification.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
