<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-python-orch mirrored_by=Grok Build: Grok 4.5 (high) -->

# Python Orchestrator Runtime

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [python/src/worktrees_hives/orchestrator.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/orchestrator.py)
- [python/src/worktrees_hives/cli.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/cli.py)
- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [python/src/worktrees_hives/babysit.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/babysit.py)
- [python/src/worktrees_hives/issue_to_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)

</details>

# Python Orchestrator Runtime

The Python Orchestrator Runtime serves as the high-level policy and coordination layer for the `worktrees-hives` project. It is responsible for discovery, partitioning work, managing the issue-to-PR and babysit lifecycles, and providing human-readable reporting. While the project is a hybrid, Python specifically owns orchestration logic that requires rapid iteration and integration with agent platform tools.

The orchestrator operates as a bridge between agent platforms and the Rust-based safety core. It enforces high-level policies, such as the three-code-fix-commit budget and repository owner allowlists, while delegating low-level, safety-critical operations (like worktree mutations and git sandbox enforcement) to the `wh` Rust binary via a versioned JSON CLI contract.

Sources: [README.md:14-25](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:121-135](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/orchestrator.py](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/orchestrator.py)

## Core Architecture and Data Flow

The runtime is structured to handle multiple concurrent subagents while maintaining strict safety boundaries. The orchestrator receives intents and context from the operator or agent platform, identifies eligible work, and schedules worker tasks.

```mermaid
flowchart TD
    AP[Agent Platform] --> PO[Python Orchestrator]
    PO --> WB[Watchlist/State Management]
    PO --> BC[Babysit Cycle]
    PO --> I2P[Issue-to-PR Workflow]
    BC & I2P --> RC[Rust Safety Core / wh]
    RC --> Git[Git / GitHub CLI / OS]
```

The diagram above illustrates how the Python runtime manages policy and coordination while relying on the Rust core for actual filesystem and version control mutations.
Sources: [README.md:27-38](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:137-149](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### Component Responsibilities

| Layer | Responsibility | Primary Files |
| :--- | :--- | :--- |
| **Orchestrator** | Concurrency management, task scheduling, and subagent status tracking. | `orchestrator.py` |
| **CLI / Watchlist** | Job persistence, state tracking, and user-facing command interface. | `cli.py` |
| **Babysit Policy** | Monitoring CI, resolving review threads, and enforcing the 3-fix commit cap. | `babysit.py` |
| **Issue-to-PR** | Workflow coordination from intake to PR creation. | `issue_to_pr.py` |

Sources: [README.md:40-47](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:158-175](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Task Orchestration and Concurrency

The `Orchestrator` class manages the execution of asynchronous worker functions. It supports bounded concurrency to prevent resource exhaustion and provides detailed reporting on task outcomes.

### Worker Specification and Results
The orchestrator uses specific data structures to define and track work:
*   **WorkerSpec**: Defines the task, including the function (`fn`), arguments, and an optional timeout.
*   **WorkerResult**: Captures the final state of a task, including elapsed time and any errors encountered.
*   **WorkerStatus**: An enumeration of possible states: `pending`, `running`, `succeeded`, `failed`, and `timed_out`.

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant W as Worker Task
    participant S as Status Callback
    
    O->>S: WorkerStatus.PENDING
    O->>W: Spawn Task (Bounded Concurrency)
    activate W
    O->>S: WorkerStatus.RUNNING
    W-->>O: Return Result / Exception
    deactivate W
    alt Success
        O->>S: WorkerStatus.SUCCEEDED
    else Failure
        O->>S: WorkerStatus.FAILED
    end
```
Sources: [python/src/worktrees_hives/orchestrator.py:10-75](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/orchestrator.py)

## Job State and Watchlist Management

The runtime tracks long-running jobs through a "Watchlist." This state is managed via the `worktrees-hives` (or `wh-orch`) CLI, which provides subcommands for adding, removing, listing, and checking jobs.

### Persistence and Safety
*   **Watchlist Path**: Stored in a JSON file defined by `WH_WATCHLIST_PATH` or platform-specific data directories. It never shadows the Rust `watched.json`.
*   **JSON Envelope**: The CLI emits responses using a "v1 envelope" which includes `ok`, `schema_version`, `command`, `data`, and `error` fields.
*   **Policy Enforcement**: The CLI enforces policies like `max_fixes` (defaulting to 3) during job creation.

Sources: [python/src/worktrees_hives/cli.py:15-60](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/cli.py), [python/src/worktrees_hives/cli.py:270-290](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/cli.py)

### Data Model: JobState
| Field | Type | Description |
| :--- | :--- | :--- |
| `job_id` | `str` | Unique identifier for the job. |
| `status` | `JobStatus` | The current lifecycle state (e.g., `healthy`, `ci_failed`). |
| `fix_count` | `int` | Number of code-fix commits pushed in the current cycle. |
| `max_fixes` | `int` | The safety cap (hard limit of 3). |
| `residual_blockers` | `list` | List of issues preventing merge (CI failures, threads). |

Sources: [python/src/worktrees_hives/cli.py:63-80](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/cli.py), [python/src/worktrees_hives/babysit.py:34-36](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Safety Invariants and Enforcement

The orchestrator is the primary enforcer of project-wide safety rules. While the Rust core provides "hard" stops, the Python runtime provides "soft" policy management and prevents unsafe instructions from reaching the core.

### The Fix Budget
A critical policy is the limit of **3 code-fix commits per PR per babysit cycle**. 
*   **Counts**: Commits changing source code, tests, or config.
*   **Does not count**: Merge commits from rebasing or PR reply comments.
*   **Behavior at Cap**: The orchestrator must stop committing, report residual issues as PR comments, and wait for a manual reset.

### Never-Merge Policy
The runtime is structurally prohibited from merging. The `issue_to_pr.py` module includes a `_is_forbidden_merge_cmd` helper that scans command arguments to block:
*   `gh pr merge`
*   REST API calls to `/merges` or `/merge` endpoints.
*   GraphQL `mergePullRequest` mutations.

Sources: [AGENTS.md:14-48](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/issue_to_pr.py:105-145](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py), [python/src/worktrees_hives/babysit.py:350-365](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Discovery and Partitioning

The orchestrator discovers work based on a configured **owner allowlist**. 
*   The allowlist is defined via the `WH_ALLOWED_OWNERS` environment variable (comma-separated).
*   If the allowlist is empty, discovery and scheduling do nothing by default to "fail closed."
*   Discovery scans for eligible GitHub or Linear issues and partitions them into independent jobs for subagents.

Sources: [README.md:76-83](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:23-28](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/babysit.py:44-65](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Conclusion

The Python Orchestrator Runtime provides the necessary flexibility for agent coordination while maintaining the project's strict safety standards. By separating high-level orchestration policy from low-level safety enforcement, the runtime allows for rapid iteration of agent skills without compromising repository integrity. The system ensures that all automated changes are isolated, capped in scope, and ultimately subject to human merge decisions.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
