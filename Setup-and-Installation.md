<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-setup mirrored_by=Grok Build: Grok 4.5 (high) -->

# Setup and Installation

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [AGENTS.md](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [crates/wh/src/main.rs](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh/src/main.rs)
- [python/pyproject.toml](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/pyproject.toml)
- [crates/wh-core/src/paths.rs](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/paths.rs)
- [Cargo.toml](https://github.com/rmems/worktrees-hives/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/Cargo.toml)
</details>

# Setup and Installation

`worktrees-hives` is a hybrid Python/Rust foundation designed to turn issues into pull requests using isolated subagents. The setup process involves building a Rust-based safety core (`wh`) and installing a Python-based orchestration package (`worktrees-hives`) that drives the high-level policy.

The project relies on a strictly defined architecture where Rust handles performance and hard safety enforcement (such as preventing unauthorized merges), while Python manages work discovery and agent coordination. Successful installation requires both environments to be configured so they can communicate via a versioned CLI/JSON contract.

Sources: [README.md:1-25](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:135-155](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## System Prerequisites

Before installing `worktrees-hives`, ensure the following dependencies are available on your system:

| Dependency | Required Version | Purpose |
| :--- | :--- | :--- |
| Rust Toolchain | 1.85 (Stable) | Compiling the `wh-core` and `wh` CLI. |
| Python | >= 3.10 | Running the `worktrees_hives` orchestrator. |
| Git | Latest | Version control and worktree management. |
| GitHub CLI (`gh`) | Latest | Performing GitHub operations (PR creation, etc.). |

Sources: [README.md:73-81](https://github.com/rmems/worktree-hive/blob/main/README.md), [python/pyproject.toml:13](https://github.com/rmems/worktree-hive/blob/main/python/pyproject.toml), [Cargo.toml:7](https://github.com/rmems/worktree-hive/blob/main/Cargo.toml)

## Rust Component Installation

The Rust workspace contains two primary crates: `wh-core` (the library) and `wh` (the CLI adapter). Compiling these provides the binary that Python invokes for sandboxed operations.

### Building the CLI
To build and install the `wh` binary to your path:

```bash
cargo build --workspace
cargo install --path crates/wh
wh --help
```

### Quality Gates
Contributors should run the following commands to ensure environment consistency:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

Sources: [README.md:83-96](https://github.com/rmems/worktree-hive/blob/main/README.md), [crates/wh/src/main.rs:1-40](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs)

## Python Component Installation

The Python orchestrator lives in the `python/` directory. It uses `hatchling` as a build backend and requires several optional dependencies for development and testing.

### Installation Steps
Install the package in editable mode to allow the orchestrator to call the `wh` binary:

```bash
python -m pip install -e './python[test]'
```

### Configuration
The Python package identifies the Rust binary location through the `WH_BIN` environment variable or the system `PATH`.

Sources: [README.md:98-106](https://github.com/rmems/worktree-hive/blob/main/README.md), [python/pyproject.toml:1-40](https://github.com/rmems/worktree-hive/blob/main/python/pyproject.toml)

## Configuration and Environment Variables

The system uses several environment variables to manage data paths and safety allowlists. These must be configured during setup to ensure the sandbox operates correctly.

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `WH_ALLOWED_OWNERS` | (Required) | Comma-separated list of GitHub owners (e.g., `acme,org`). |
| `WH_WORKTREE_BASE` | `~/.local/share/worktrees-hives/worktrees` | The root directory for all isolated agent worktrees. |
| `WH_STATE_PATH` | `~/.local/share/worktrees-hives/watched.json` | Path to the persistent job state file. |
| `WH_BIN` | `wh` (from `PATH`) | Path to the compiled Rust `wh` binary. |

Sources: [README.md:58-69](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:195-202](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/paths.rs:75-100](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs)

## Architecture Overview

The following diagram illustrates how the components interact after a successful installation. The setup ensures that the **Agent Skill** layer triggers **Python Orchestration**, which in turn executes safety-validated operations through the **Rust CLI**.

```mermaid
flowchart TD
    subgraph UserSpace [Agent / SKILL.md]
        A[Intent / Context]
    end
    subgraph PythonLayer [Python: worktrees_hives]
        B[Discovery] --> C[Orchestration Policy]
        C --> D[Subprocess Bridge]
    end
    subgraph RustLayer [Rust: wh / wh-core]
        E[JSON CLI Entry] --> F[Hard Safety Enforcement]
        F --> G[Path Sandboxing]
    end
    subgraph Externals [External Tools]
        H[git]
        I[gh CLI]
    end

    A -- "Calls" --> B
    D -- "JSON Envelope v1" --> E
    G -- "Allowlisted Subprocess" --> H
    G -- "Allowlisted Subprocess" --> I
```

This multi-layered approach ensures that even if a Python bug occurs, the Rust safety core will block unsafe git mutations.

Sources: [README.md:27-45](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:143-160](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Path Sandboxing Logic

During setup, the Rust core resolves platform-specific paths for data storage. The following logic is used by `wh-core` to determine base directories:

*   **Linux/Unix:** Respects `$XDG_DATA_HOME`, falling back to `~/.local/share`.
*   **macOS:** Uses `~/Library/Application Support`.
*   **Windows:** Uses `%APPDATA%`, falling back to `%USERPROFILE%\AppData\Roaming`.

The directory structure created during first run follows this pattern:
`{WH_WORKTREE_BASE}/{owner}/{repo}/{job_id}`.

Sources: [crates/wh-core/src/paths.rs:13-45](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs), [crates/wh-core/src/paths.rs:114-122](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/paths.rs)

## Summary

Setting up `worktrees-hives` requires a functioning Rust 1.85+ toolchain and Python 3.10+ environment. Once the `wh` binary is built and the Python package is installed, the system is governed by the `WH_ALLOWED_OWNERS` allowlist and the `WH_WORKTREE_BASE` sandbox. This ensures all agent activities are isolated and restricted to safe, non-merging git operations.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
