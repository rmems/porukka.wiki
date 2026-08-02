<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-rust-supervisor mirrored_by=Grok Build: Grok 4.5 (high) -->

# Process Supervision

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/wh-core/src/supervisor.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/supervisor.rs)
- [crates/wh/src/main.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh/src/main.rs)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [SKILL.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
</details>

# Process Supervision

Process Supervision within the `worktrees-hives` project is a critical safety and management layer that governs the execution of external commands, particularly `git` and `gh`. It acts as a "hard enforcement" boundary implemented in Rust (`wh-core`) to ensure that even if higher-level orchestration layers (like Python) or agent prompts fail, unsafe operations are blocked at the process boundary.

The system provides process-group isolation, wall-clock timeouts, and concurrency throttling. It is designed to wrap sensitive mutations, verifying repository states (like branch names) immediately before execution to mitigate time-of-check/time-of-use (TOCTOU) risks.

Sources: [crates/wh-core/src/supervisor.rs:1-12](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/supervisor.rs), [README.md:14-25](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:143-155](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Architecture and Concurrency

The supervision system is structured as a Rust library in `wh-core` and exposed via the `wh supervisor` CLI. It uses a semaphore-based concurrency model to limit the number of simultaneous active processes.

### Supervision Flow
The following diagram illustrates the lifecycle of a supervised process from command validation to execution and cleanup.

```mermaid
flowchart TD
    Start[Command Request] --> Policy[Policy Check]
    Policy --> |Rejected| Error[Policy Violation]
    Policy --> |Accepted| Queue[Acquire Permit]
    Queue --> |Timeout| TimeoutResult[Timed Out]
    Queue --> |Permit Granted| BranchCheck[Verify Branch]
    BranchCheck --> |Mismatch| BranchError[Branch Violation]
    BranchCheck --> |Match| Spawn[Spawn Process]
    Spawn --> |Monitor| Pipes[Capture Stdout/Stderr]
    Pipes --> |Wall-clock Timeout| Kill[Kill Process Group]
    Pipes --> |Completion| Collect[Collect Output]
    Kill --> Collect
    Collect --> End[Return SupervisedOutput]
```
The supervision flow ensures that permits are acquired and branches are verified before any process is actually spawned.
Sources: [crates/wh-core/src/supervisor.rs:136-193](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/supervisor.rs), [crates/wh-core/src/supervisor.rs:219-289](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/supervisor.rs)

### Component Overview

| Component | Responsibility |
| :--- | :--- |
| `Supervisor` | Manages the semaphore for `max_parallel` and tracks active/peak process counts. |
| `RunOptions` | Holds configuration like `expected_branch` and the `repo` path for verification. |
| `ActiveGuard` | An RAII guard that manages concurrency accounting, ensuring permits are released on drop. |
| `SupervisedOutput` | Structured result containing exit codes, captured pipes, and failure classifications. |

Sources: [crates/wh-core/src/supervisor.rs:60-128](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/supervisor.rs)

## Safety Enforcement Policy

The supervisor enforces a "deny-by-default" policy for several classes of commands to prevent accidental data loss or unauthorized repository mutations.

### Forbidden Wrappers and Launchers
The supervisor explicitly rejects shells, interpreters, and launchers. This prevents agents from bypassing safety checks via command quoting or sub-shells. Forbidden programs include:
*   **Shells:** `sh`, `bash`, `cmd`, `powershell`, `zsh`.
*   **Launchers/Tunnels:** `sudo`, `xargs`, `env`, `nohup`, `curl`, `nc`.
*   **Interpreters:** `python`, `perl`, `ruby`, `node`, `deno`.

Sources: [crates/wh-core/src/supervisor.rs:341-413](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/supervisor.rs)

### Hard Safety Stops
The Rust core implements mandatory rules for `git` and `gh` operations:
*   **Never Merge:** Commands like `gh pr merge` or `git merge` are blocked at the binary boundary.
*   **Force-Push Protection:** Bare `--force` or `-f` flags are rejected; only `--force-with-lease` is permitted for rebasing.
*   **Path Sandboxing:** Operations must stay within the `WH_WORKTREE_BASE` or the default platform user-data directory.
*   **Branch Verification:** Mutating commands require an `--expected-branch` argument. The supervisor verifies that `HEAD` matches this branch immediately before spawning the process.

Sources: [AGENTS.md:15-37](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/supervisor.rs:300-340](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/supervisor.rs), [REVIEW.md:27-40](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

## Execution and Isolation

The supervisor handles the technical complexities of process management across different operating systems.

### Process Isolation and Cleanup
*   **Unix:** The supervisor spawns processes with `process_group(0)`. Upon timeout or termination, it sends `SIGKILL` to the entire process group (negative PID), ensuring that child processes (like those spawned by a script) are also reaped.
*   **Windows:** The system uses `kill_on_drop`, but currently lacks full Job Object support; only direct children are killed, while grandchildren might outlive the supervisor.
*   **Pipe Management:** To avoid deadlocks, the supervisor concurrently reads `stdout` and `stderr` using async tasks, capping capture at 1,048,576 bytes (1 MB) per stream to prevent memory exhaustion.

Sources: [crates/wh-core/src/supervisor.rs:13-25](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/supervisor.rs), [crates/wh-core/src/supervisor.rs:32](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/supervisor.rs), [crates/wh-core/src/supervisor.rs:498-540](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/supervisor.rs)

### Error Classification
The supervisor categorizes failures into stable codes suitable for machine consumption (JSON envelopes).

| Code | Description |
| :--- | :--- |
| `SPAWN_FAILED` | The process could not be started (e.g., binary not found). |
| `TIMED_OUT` | The wall-clock timeout fired during execution or while waiting for a permit. |
| `KILLED` | The process was terminated by a signal or the supervisor without a specific timeout. |
| `NON_ZERO_EXIT` | The command completed but returned a failure status. |

Sources: [crates/wh-core/src/supervisor.rs:37-52](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/supervisor.rs)

## CLI and Integration

The `wh supervisor run` command allows users and the Python orchestrator to execute commands under this safety layer.

```bash
wh supervisor run --timeout 60 --expected-branch feature-1 --repo ./my-repo -- git push origin feature-1
```

### JSON Contract
When invoked with the `--json` flag, the CLI wraps results in a versioned JSON envelope. Success at the supervisor level (even if the child command fails) returns `ok: true`, with the structured command result inside the `data` field. Policy violations (like attempting a merge) return `ok: false` with an exit code of `2`.

```json
{
  "ok": true,
  "schema_version": 1,
  "command": "supervisor.run",
  "data": {
    "exit_code": 0,
    "timed_out": false,
    "killed": false,
    "stdout": "...",
    "stderr": "..."
  },
  "error": null
}
```
Sources: [crates/wh/src/main.rs:156-200](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs), [crates/wh/src/main.rs:88-100](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs), [AGENTS.md:130-136](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Summary

Process Supervision serves as the authoritative safety layer of the `worktrees-hives` platform. By implementing hard stops in Rust, it ensures that high-level agents cannot violate core invariants—such as the prohibition on automated merging or destructive force-pushes—regardless of the orchestrator's state or prompt engineering. Through strict command allowlisting, process-group isolation, and resource limits, it provides a robust environment for autonomous coding agents to operate safely within isolated worktrees.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
