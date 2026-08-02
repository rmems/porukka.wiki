<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-sandboxing mirrored_by=Grok Build: Grok 4.5 (high) -->

# Path Sandboxing & Isolation

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/wh-core/src/paths.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/paths.rs)
- [crates/wh-core/src/worktree.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/worktree.rs)
- [crates/wh-core/src/git_safe.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/git_safe.rs)
- [python/src/worktrees_hives/claim.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/claim.py)
- [python/src/worktrees_hives/issue_to_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
</details>

# Path Sandboxing & Isolation

Path Sandboxing and Isolation in `worktrees-hives` is a critical safety mechanism designed to ensure that automated coding agents operate strictly within designated, isolated environments. The system prevents agents from modifying files outside their assigned job boundaries by enforcing a rigid directory structure and validating all path manipulations against a configured base.

This multi-layered defense starts at the Python orchestration layer and is finalized by hard enforcement in the Rust core (`wh-core`). By resolving all paths relative to a sandboxed root and rejecting traversal attempts (e.g., `..`), the system ensures that no agent can escape its assigned worktree or impact the main repository or other active jobs.

Sources: [AGENTS.md:144-162](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/paths.rs:1-6](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs)

## Architecture and Core Components

The isolation architecture is divided between high-level orchestration policy in Python and low-level safety enforcement in Rust.

### Worktree Directory Structure
The system enforces a hierarchical path layout for every job:
`{worktree_root}/{owner}/{repo}/{job_id}`.

- **worktree_root**: The base directory for all isolated environments.
- **owner**: The GitHub repository owner.
- **repo**: The repository name.
- **job_id**: A unique identifier for the specific task (e.g., `gh-42` or `issue-10`).

Sources: [crates/wh-core/src/paths.rs:104-106](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs), [python/src/worktrees_hives/claim.py:19-21](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/claim.py)

### Component Responsibilities

| Layer | Responsibility | Primary Mechanism |
| :--- | :--- | :--- |
| **Python Orchestrator** | Orchestration policy and initial path derivation. | `ClaimManager.derive_path` and `IssueToPr._worktree_path`. |
| **Rust Core (`wh-core`)** | Hard enforcement, canonicalization, and symlink rejection. | `WorktreeManager`, `canonicalize_for_tools`, and `reject_symlink_components_under`. |
| **Git/OS** | Final execution of worktree creation. | `git worktree add` within derived paths. |

Sources: [AGENTS.md:164-180](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/claim.py:10-15](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/claim.py)

## Path Derivation and Validation Logic

Isolation is maintained by strictly validating every segment of a path before it is used for filesystem operations.

### Segment Validation
Both Python and Rust layers validate individual path segments (`owner`, `repo`, `job_id`) to ensure they do not contain separators (`/` or `\`), drive letters, or traversal components (`..`).

```rust
fn validate_path_segment(field: &'static str, value: &str) -> crate::error::Result<()> {
    let invalid = value.is_empty()
        || value == "."
        || value == ".."
        || value.chars().any(std::path::is_separator)
        // ... (additional logic to ensure exactly one normal component)
    if invalid {
        return Err(Error::InvalidSegment { field, value: value.to_owned() });
    }
    Ok(())
}
```
Sources: [crates/wh-core/src/paths.rs:149-166](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs), [python/src/worktrees_hives/issue_to_pr.py:465-478](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

### Canonicalization and Escape Prevention
To prevent OS-level path aliases (like macOS `/var` vs `/private/var`) or symlinks from bypassing sandbox checks, the Rust core canonicalizes the base path. It also implements a specific check to reject symlink components that appear *under* the base path, preventing "planted" escape links.

```mermaid
flowchart TD
    A[Start: Derived Path] --> B{Strip Prefix: Base}
    B -- Not Under Base --> C[FAIL: Sandbox Violation]
    B -- Under Base --> D[Iterate Components]
    D --> E{Is Component Symlink?}
    E -- Yes --> F[FAIL: Sandbox Violation]
    E -- No --> G{Next Component?}
    G -- Yes --> D
    G -- No --> H[SUCCESS: Path Safe]
```
The diagram shows the logic used in `reject_symlink_components_under` to ensure no component of the relative path is a symlink.
Sources: [crates/wh-core/src/worktree.rs:218-245](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs), [crates/wh-core/src/paths.rs:114-147](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs)

## Multi-Layer Enforcement Flow

The enforcement process follows a strict sequence from the agent's intent down to the Rust binary boundary.

### Sequence of Isolation Checks

```mermaid
sequenceDiagram
    participant Agent as "Agent/Skill"
    participant Python as "Python Orchestrator"
    participant Rust as "Rust Core (wh)"
    participant Git as "Git/FS"

    Agent->>Python: Claim Job (Owner, Repo, Issue)
    Python->>Python: Derive & Validate Relative Path
    Python->>Rust: wh worktree create [args]
    Note over Rust: Hard Enforcement Layer
    Rust->>Rust: Canonicalize Base Path
    Rust->>Rust: Validate Segments & Rejection Traversal
    Rust->>Rust: Verify Path is within Sandbox Base
    Rust->>Rust: Check for Symlinks under Base
    Rust->>Git: git worktree add [sandboxed_path]
    Git-->>Rust: Success
    Rust-->>Python: JSON Response (Path, Branch)
    Python->>Python: Final Verification (Is Directory?)
```
This diagram illustrates how isolation is checked at every stage of a job claim.
Sources: [AGENTS.md:144-159](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/claim.py:100-117](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/claim.py), [crates/wh-core/src/worktree.rs:53-110](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs)

## External Command Sandboxing

Isolation extends to how `git` and `gh` commands are executed. The `git_safe` module in Rust ensures that even valid commands do not interact with paths outside the sandbox.

- **Clone Destination**: `git clone` and `gh repo clone` destinations are checked. If a destination is absolute or contains `..`, it is rejected.
- **Config Files**: Commands like `git config -f <path>` are inspected to ensure the config file resides within the worktree.
- **Remote Helpers**: Exec options like `--receive-pack` or `ext::` transport URLs are blocked as they could be used to execute arbitrary commands outside the sandbox.

Sources: [crates/wh-core/src/git_safe.rs:260-310](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [crates/wh-core/src/git_safe.rs:418-433](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

## Configuration and Environment Overrides

The sandboxing behavior can be influenced by environment variables, which the Rust core uses to resolve the authoritative base paths.

| Variable | Purpose | Default Behavior |
| :--- | :--- | :--- |
| `WH_WORKTREE_BASE` | Overrides the root directory for all job worktrees. | `{user_data_dir}/worktrees-hives/worktrees` |
| `WH_STATE_PATH` | Overrides the path to the `watched.json` job store. | `{user_data_dir}/worktrees-hives/watched.json` |
| `WH_ALLOWED_OWNERS` | Restricts operations to specific GitHub organizations/users. | Deny-by-default if empty. |

Sources: [crates/wh-core/src/paths.rs:77-102](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs), [AGENTS.md:200-205](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/claim.py:34-42](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/claim.py)

## Summary of Isolation Rules
- **No Path Escape**: No path used by an agent or the orchestrator may resolve to a location outside the `WH_WORKTREE_BASE`.
- **Segment Integrity**: `owner`, `repo`, and `job_id` must be alphanumeric and contain no filesystem separators.
- **Symlink Prohibition**: No directory component within the sandbox (under the base) may be a symlink.
- **Authority**: Rust `wh-core` is the final authority on path safety; Python checks are for early error reporting and developer convenience.

Sources: [AGENTS.md:27-32](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/worktree.rs:218-226](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs), [python/src/worktrees_hives/issue_to_pr.py:446-462](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
