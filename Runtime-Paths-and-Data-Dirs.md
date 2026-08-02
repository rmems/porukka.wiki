<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-runtime-paths mirrored_by=Grok Build: Grok 4.5 (high) -->

# Runtime Paths & Data Dirs

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [crates/wh-core/src/paths.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/paths.rs)
- [crates/wh-core/src/worktree.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/worktree.rs)
- [python/src/worktrees_hives/issue_to_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)
- [python/tests/test_paths.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_paths.py)
- [python/tests/test_claim.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_claim.py)
</details>

# Runtime Paths & Data Dirs

The `worktrees-hives` project utilizes a structured filesystem convention to manage isolated agent work environments, persistent state, and cross-platform data compatibility. The system is designed as a Python/Rust hybrid where the Rust core (`wh-core`) serves as the authoritative layer for path resolution and sandbox enforcement.

This architecture ensures that coding agents operate within strictly defined boundaries, preventing path traversal attacks and ensuring that runtime data—such as git worktrees and job state files—are stored in platform-appropriate locations.

Sources: [AGENTS.md:158-175](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/paths.rs:1-10](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs)

## Platform Data Resolution

The system implements platform-aware resolution for user data directories, adhering to XDG standards on Linux, Application Support conventions on macOS, and AppData standards on Windows.

### Data Directory Mapping
The following table describes how the base data directory is resolved across different Operating Systems:

| OS | Primary Location | Fallback Location |
| :--- | :--- | :--- |
| **Windows** | `%APPDATA%` | `%USERPROFILE%\AppData\Roaming` |
| **macOS** | `~/Library/Application Support` | OS Temp Directory |
| **Linux/Unix** | `$XDG_DATA_HOME` | `~/.local/share` |

Sources: [crates/wh-core/src/paths.rs:13-43](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs), [python/tests/test_paths.py:34-60](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_paths.py)

### Path Normalization
Rust's `wh-core` performs specific normalization to ensure compatibility with external tools like `git`. On Windows, the system strips "verbatim" prefixes (e.g., `\\?\`) added by `std::fs::canonicalize`, as Git for Windows frequently rejects these paths during `worktree add` operations.

Sources: [crates/wh-core/src/paths.rs:113-157](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs)

## State and Worktree Hierarchies

Runtime data is categorized into two primary structures: persistent state (JSON) and ephemeral but isolated job worktrees.

### Persistent State
The `StateRoot` manages durable state files. By default, it creates a `worktrees-hives` subdirectory within the resolved user data directory. The primary state file is `watched.json`, which tracks active jobs and subagents.

```mermaid
flowchart TD
    UserDir[User Data Dir] --> AppDir[worktrees-hives]
    AppDir --> State[watched.json]
    AppDir --> WTBase[worktrees/]
    
    subgraph Path Overrides
        EnvState[WH_STATE_PATH] -.-> State
        EnvWT[WH_WORKTREE_BASE] -.-> WTBase
    end
```
*The diagram shows the hierarchy of data directories and how environment variables can override default locations.*

Sources: [crates/wh-core/src/paths.rs:49-106](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs)

### Worktree Sandbox Structure
Worktrees are organized in a strict four-tier hierarchy to ensure isolation between different owners, repositories, and specific job IDs. This structure is enforced to prevent agents from editing files outside their assigned boundaries.

**Standard Hierarchy:** `{WH_WORKTREE_BASE}/{owner}/{repo}/{job_id}`

Sources: [AGENTS.md:195-201](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/worktree.rs:55-63](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs)

## Path Validation and Safety

The project implements "hard enforcement" of path safety in the Rust core to prevent path traversal and sandbox escapes.

### Sandbox Enforcement Logic
1. **Segment Validation**: Every path component (`owner`, `repo`, `job_id`) is checked to ensure it does not contain separators (`/` or `\`), is not empty, and is not a special directory marker like `..` or `.`.
2. **Symlink Rejection**: The `WorktreeManager` explicitly rejects symlink components that exist *under* the worktree base. This prevents agents from using symlinks to "escape" the sandbox and access arbitrary system files.
3. **Canonical Comparison**: When removing or verifying worktrees, the system canonicalizes both the base and the target path to ensure the target truly resides within the base directory.

```mermaid
flowchart TD
    Input[Path Request] --> SegVal[Validate Segments: No .. or /]
    SegVal --> CanBase[Canonicalize Base]
    CanBase --> SymCheck[Reject Symlinks under Base]
    SymCheck --> PrefixCheck{Starts with Base?}
    PrefixCheck -- No --> Fail[SandboxViolation Error]
    PrefixCheck -- Yes --> Success[Permit Operation]
```
*Logic flow for validating path requests within the Rust safety core.*

Sources: [crates/wh-core/src/worktree.rs:260-316](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs), [crates/wh-core/src/paths.rs:166-184](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs), [python/src/worktrees_hives/issue_to_pr.py:461-489](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

## Configuration Summary

The following environment variables control the runtime path behavior of the system:

| Variable | Description | Default Location |
| :--- | :--- | :--- |
| `WH_STATE_PATH` | Path to the `watched.json` state file. | `{user_data}/worktrees-hives/watched.json` |
| `WH_WORKTREE_BASE`| Root directory for all isolated agent worktrees. | `{user_data}/worktrees-hives/worktrees` |
| `WH_BIN` | Path to the `wh` Rust binary (used by Python). | Resolved from `PATH` |
| `XDG_DATA_HOME` | Linux-specific data root override. | `~/.local/share` |

Sources: [AGENTS.md:195-201](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/paths.rs:98-106](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs)

## Summary
The runtime path architecture in `worktrees-hives` serves as a critical security boundary. By centralizing path resolution in Rust and employing strict segment validation, the system ensures that multi-agent orchestration remains isolated and safe across Windows, macOS, and Linux environments. These paths provide the necessary structure for the "Hive" runtime to manage job states and repository worktrees without risk of cross-boundary interference.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
