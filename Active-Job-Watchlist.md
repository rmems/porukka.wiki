<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-watchlist mirrored_by=Grok Build: Grok 4.5 (high) -->

# Active Job Watchlist

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [python/src/worktrees_hives/watchlist.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/watchlist.py)
- [python/src/worktrees_hives/cli.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/cli.py)
- [python/tests/test_watchlist.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_watchlist.py)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [crates/wh-core/src/state.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/state.rs)
- [python/src/worktrees_hives/__init__.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/__init__.py)
</details>

# Active Job Watchlist

The **Active Job Watchlist** is a persistent state management system within the Python orchestration layer of the `worktrees-hives` project. Its primary purpose is to track the lifecycle of hive jobs—ranging from issue discovery to pull request completion—across multiple check cycles. It serves as the source of truth for the Python orchestrator to determine which jobs require action, such as spawning worker agents or monitoring CI status.

The system is designed with a hybrid architecture in mind. While the Rust core manages high-performance operations and hard safety enforcement (like worktree isolation), the Python Watchlist handles high-level policy, job partitioning, and fix-budget accounting. It ensures that mutations to job states are atomic and synchronized across different processes using file-based locking mechanisms.

Sources: [python/src/worktrees_hives/watchlist.py:1-20](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py), [AGENTS.md:155-175](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:20-40](https://github.com/rmems/worktree-hive/blob/main/README.md)

## Architecture and Data Flow

The Watchlist operates as a persistent JSON-backed store, distinct from the Rust-managed `watched.json`. It utilizes an atomic "write-then-rename" strategy to prevent state corruption and employs cross-process exclusive locking to serialize mutations.

### Component Relationship
The following diagram illustrates how the Python Watchlist interacts with external configuration and the filesystem.

```mermaid
flowchart TD
    Env[WH_WATCHLIST_PATH / WH_ALLOWED_OWNERS] --> Watchlist[Watchlist Instance]
    Watchlist --> Lock[File Lock: .watchlist.json.lock]
    Lock --> JSON[Data Store: watchlist.json]
    JSON --> JobState[JobState Objects]
    Watchlist -.-> Rust[Rust wh-core State]
```
The Python Watchlist remains separate from the Rust `watched.json` array store to avoid schema conflicts until unification is implemented.
Sources: [python/src/worktrees_hives/watchlist.py:18-25](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py), [crates/wh-core/src/state.rs:15-30](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/state.rs)

### Atomic Update Flow
When a job state is updated (e.g., status change or fix count increment), the system follows a strict serialization pattern:

```mermaid
sequenceDiagram
    participant CLI as Orchestrator/CLI
    participant WL as Watchlist Module
    participant Lock as Lock File
    participant Disk as JSON Store

    CLI->>WL: add() / update_status()
    WL->>Lock: Acquire fcntl/msvcrt Lock
    WL->>Disk: Load Current State
    WL->>WL: Mutate In-Memory Jobs
    WL->>Disk: Write Temp File (.watched-*.tmp)
    Disk-->>WL: Success
    WL->>Disk: Atomic Rename (os.replace)
    WL->>Lock: Release Lock
    WL-->>CLI: Return JobState
```
Sources: [python/src/worktrees_hives/watchlist.py:130-165](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py), [python/src/worktrees_hives/watchlist.py:270-285](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py)

## Data Models and State

The system revolves around the `JobState` dataclass, which captures the identity, location, and progress of a single hive job.

### Job State Fields
| Field | Type | Description |
| :--- | :--- | :--- |
| `job_id` | `str` | Unique identifier for the job. |
| `owner` / `repo` | `str` | Repository ownership details (controlled by allowlist). |
| `status` | `JobStatus` | Enum: `pending`, `in_progress`, `blocked`, `completed`, `failed`. |
| `fix_count` | `int` | Number of code-fix commits pushed in the current cycle. |
| `max_fixes` | `int` | Maximum allowed fixes (Safety ceiling of 3). |
| `residual_blockers`| `list[str]` | List of issues preventing PR merging (CI failures, conflicts). |
| `pr_number` | `int?` | The associated GitHub Pull Request number. |

Sources: [python/src/worktrees_hives/watchlist.py:46-75](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py), [python/src/worktrees_hives/cli.py:53-70](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/cli.py)

### The Fix Budget Policy
A critical safety invariant is the **Fix Cap**. Each PR is limited to a maximum of 3 code-fix commits per babysit cycle. The Watchlist enforces this by calculating `fix_budget_remaining`.
Sources: [AGENTS.md:54-70](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/watchlist.py:84-88](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py)

## Job Categorization (The Check Cycle)

The `check()` method is the core logic used by the orchestrator to determine next steps. It categorizes jobs based on their current state and blockers.

```mermaid
graph TD
    Start[Job Entry] --> Status{Status?}
    Status -- Completed/Failed --> Done[done]
    Status -- In Progress --> Active[in_progress]
    Status -- Other --> Blockers{Has Blockers?}
    
    Blockers -- Yes --> Budget{Budget > 0?}
    Budget -- Yes --> NeedsFix[needs_fix]
    Budget -- No --> Blocked[blocked]
    
    Blockers -- No --> PR{Has PR?}
    PR -- No --> NeedsPR[needs_pr]
    PR -- Yes --> Ready[ready]
```
Sources: [python/src/worktrees_hives/watchlist.py:535-580](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py), [python/src/worktrees_hives/cli.py:165-180](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/cli.py)

## Safety and Enforcement

The Watchlist implements several safety layers to prevent unauthorized access or project-wide instability:

1.  **Owner Allowlist**: Access is restricted via the `WH_ALLOWED_OWNERS` environment variable. If empty, the system denies all operations by default.
    *   `load_allowed_owners_from_env()`: Parses comma-separated owner strings.
    *   `_owner_allowed()`: Validates jobs during `add()` or `load()`.
2.  **Safety Ceiling**: Even if a user requests a higher `max_fixes`, the system clamps the value to `MAX_FIXES_CEILING` (3) during write and increment operations.
3.  **Corruption Quarantine**: If the JSON state is unparseable, the system moves the file to a `.corrupt.<timestamp>` path and raises `CorruptStateError` to prevent silent data loss.

Sources: [python/src/worktrees_hives/watchlist.py:27-40](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py), [python/src/worktrees_hives/watchlist.py:188-210](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py), [python/src/worktrees_hives/watchlist.py:440-455](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py)

## Command Line Interface (wh-orch)

The Python orchestrator provides a CLI (entry point `wh-orch` or `worktrees-hives`) to manage the watchlist. It supports both human-readable output and machine-readable JSON envelopes.

### Watchlist CLI Commands
| Command | Arguments | Description |
| :--- | :--- | :--- |
| `watchlist add` | `job_id`, `owner`, `repo`, `branch` | Registers a new job under the allowlist. |
| `watchlist remove`| `job_id` | Deletes a job from persistent state. |
| `watchlist list` | `--owner`, `--repo`, `--status` | Filters and displays current jobs. |
| `watchlist check` | `--owner`, `--repo` | Categorizes jobs into action buckets (needs_pr, etc.). |

Sources: [python/src/worktrees_hives/cli.py:220-270](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/cli.py), [python/src/worktrees_hives/__init__.py:60-80](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/__init__.py)

### JSON Envelope v1
When the `--json` flag is used, the CLI wraps data in a versioned envelope:
```json
{
  "ok": true,
  "schema_version": 1,
  "command": "watchlist.add",
  "data": { "job": { ... } },
  "error": null
}
```
Sources: [python/src/worktrees_hives/cli.py:39-50](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/cli.py), [python/tests/test_watchlist.py:650-675](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_watchlist.py)

## Summary
The Active Job Watchlist is the policy-enforcement heart of the Python orchestration layer. By maintaining a durable, locked, and allowlisted state of all jobs, it enables the `worktrees-hives` project to safely babysit multiple PRs while strictly adhering to fix-budget and repository-scope constraints. It ensures that worker agents operate only within allowed boundaries and provides clear, actionable categories for the hive runtime to process.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
