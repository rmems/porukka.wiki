<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-job-state mirrored_by=Grok Build: Grok 4.5 (high) -->

# Durable Job State Tracking

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/wh-core/src/state.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/state.rs)
- [crates/wh-core/src/status.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/status.rs)
- [python/src/worktrees_hives/watchlist.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/watchlist.py)
- [crates/wh/src/main.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh/src/main.rs)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
</details>

# Durable Job State Tracking

Durable Job State Tracking is a core system within the `worktrees-hives` project designed to persist the lifecycle and metadata of coding agent jobs. The system ensures that information regarding worktree locations, git branches, process states, and CI status remains consistent across restarts and multiple execution cycles. It employs a hybrid architecture where Rust provides hard safety and atomic persistence for high-performance needs, while Python handles high-level orchestration policy and complex job categorization.

The state tracking mechanism is divided into two primary stores: the Rust-managed `watched.json` (tracked via `wh-core`) and the Python-managed `watchlist.json`. These stores allow the system to supervise child processes, track fix budgets, and maintain isolation between multiple agents working in different worktrees simultaneously.
Sources: [AGENTS.md:120-137](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/watchlist.py:17-23](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py)

## Architecture and Persistence

The system uses a hybrid approach for data persistence. Rust's `wh-core` implements atomic writes and durable job state to ensure that process boundaries and safety policies (such as branch verification) are always enforced. Python's `Watchlist` provides a separate, orchestrated view of jobs, focusing on fix counts, residual blockers, and PR relationships.

### Hybrid State Split

| Layer | Primary Store | Responsibility |
| :--- | :--- | :--- |
| **Rust Core** | `watched.json` | Atomic persistence, process state (Running/Failed), CI status classification, and safety enforcement. |
| **Python Orchestrator** | `watchlist.json` | Orchestration policy, fix budget accounting, stack management, and high-level job categorization. |

Sources: [AGENTS.md:120-137](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/watchlist.py:17-23](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py), [crates/wh-core/src/state.rs:6-10](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/state.rs)

### Atomic Write Flow
To prevent data corruption, especially during concurrent access, the system uses an atomic write pattern involving temporary files and file renaming.

```mermaid
flowchart TD
    Start[Initiate Save] --> Lock[Acquire Exclusive Lock]
    Lock --> Load[Reload Current State]
    Load --> Temp[Create .tmp file]
    Temp --> Write[Write JSON Data]
    Write --> Replace[Atomic Rename/Replace]
    Replace --> Unlock[Release Lock]
    Unlock --> End[Persistence Complete]
```
The Python implementation uses `msvcrt.locking` on Windows and `fcntl.flock` on Unix-like systems to ensure cross-process safety when modifying the `watchlist.json`.
Sources: [python/src/worktrees_hives/watchlist.py:87-138](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py), [crates/wh-core/src/state.rs:12-25](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/state.rs)

## Data Models and Schema

The system tracks jobs through several key data structures that define their lifecycle and relationship to GitHub entities.

### Job Status and State
The `JobStatus` struct (Rust) and `JobState` class (Python) represent the core metadata of a job.

| Field | Type | Description |
| :--- | :--- | :--- |
| `job_id` | `String` | Unique identifier (e.g., `wh-347`). |
| `owner` | `String` | Repository owner (e.g., `acme`). |
| `repo` | `String` | Repository name. |
| `branch` | `String` | The feature branch assigned to the job. |
| `process_state` | `Enum` | Current lifecycle (Pending, Running, Completed, Failed, Cancelled). |
| `ci_class` | `Enum` | CI result for head commit (Pass, Fail, Pending, Unknown). |
| `fix_count` | `int` | Number of code-fix commits pushed in the current cycle. |
| `max_fixes` | `int` | Maximum allowed fixes (default 3). |

Sources: [crates/wh-core/src/status.rs:62-83](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/status.rs), [python/src/worktrees_hives/watchlist.py:46-62](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py)

### Process Lifecycle State Machine
Jobs transition through various states tracked by the supervisor and watchlist.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Running : Supervisor Spawn
    Running --> Completed : Success
    Running --> Failed : Error / Timeout
    Running --> Cancelled : Operator Intervention
    Failed --> Pending : Retry Cycle
    Completed --> [*]
```
Sources: [crates/wh-core/src/status.rs:11-23](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/status.rs), [python/src/worktrees_hives/watchlist.py:37-43](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py)

## Security and Policy Enforcement

State tracking is tightly coupled with the project's safety invariants, particularly the "never-merge" policy and the fix-commit budget.

### Fix Budget Accounting
The `Watchlist` tracks the number of commits pushed per PR per babysit cycle. Per `AGENTS.md`, each PR is limited to a maximum of 3 code-fix commits per cycle. The `increment_fix_count` method in Python enforces this by checking both per-job limits and safety ceilings.
Sources: [AGENTS.md:38-48](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/watchlist.py:382-419](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py)

### Path Sandboxing
Worktree paths are derived and validated against a configured base path. The system rejects path traversal (`..`) or symlink-based escapes under the base. The state store records these absolute paths to ensure agents always operate within their assigned boundary.
Sources: [AGENTS.md:157-162](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/watchlist.py:78-84](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py)

## Job Querying and Reporting

The Rust CLI provides commands to view the current state of jobs, emitting JSON for machine consumption or human-readable text.

### CLI Integration
The `wh status` and `wh jobs` commands interact with the core state modules to report on current work.

```rust
// crates/wh/src/main.rs:264-278
fn run_with_jobs(
    json: bool,
    command_name: &'static str,
    jobs: Vec<wh_core::status::JobStatus>,
    stdout: &mut impl Write,
) -> io::Result<()> {
    if json {
        let response = wh_core::status::status_response(command_name, jobs);
        serde_json::to_writer(&mut *stdout, &response).map_err(io::Error::other)?;
        stdout.write_all(b"\n")?;
    } else {
        // ... human readable output ...
    }
}
```
Sources: [crates/wh/src/main.rs:264-287](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs), [crates/wh-core/src/status.rs:88-111](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/status.rs)

### Response Envelope
All JSON responses follow a versioned schema to ensure compatibility between Rust and Python.

```json
{
  "ok": true,
  "schema_version": 1,
  "command": "cli.status",
  "data": {
    "jobs": [
      {
        "job_id": "wh-100",
        "owner": "acme",
        "repo": "example-org",
        "worktree_path": "/tmp/worktrees/acme/example-org/wh-100",
        "branch": "feature/status-json-cli",
        "process_state": "running",
        "ci_class": "pending"
      }
    ]
  },
  "error": null
}
```
Sources: [crates/wh-core/src/status.rs:113-146](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/status.rs), [AGENTS.md:175-182](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Summary
Durable Job State Tracking provides the foundation for agent reliability within `worktrees-hives`. By using atomic JSON persistence and a dual-layer architecture (Rust for hard safety/process state and Python for orchestration policy), the project ensures coding agents remain isolated, sandboxed, and compliant with safety guardrails such as the fix-commit budget.
Sources: [AGENTS.md:120-137](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/watchlist.py:17-23](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
