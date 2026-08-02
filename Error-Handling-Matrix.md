<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-error-handling mirrored_by=Grok Build: Grok 4.5 (high) -->

# Error Handling Matrix

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/wh-core/src/error.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/error.rs)
- [crates/wh-core/src/git_safe.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/git_safe.rs)
- [crates/wh-core/src/status.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/status.rs)
- [python/src/worktrees_hives/issue_to_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)
- [crates/wh/src/main.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh/src/main.rs)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
</details>

# Error Handling Matrix

## Introduction
The Error Handling Matrix in `worktrees-hives` defines a multi-layered strategy for identifying, reporting, and recovering from failures across its Python/Rust hybrid architecture. The system distinguishes between soft-policy orchestration errors in Python and hard-enforcement safety violations in the Rust core (`wh-core`). Errors are categorized into machine-readable codes to ensure that the orchestrator can classify failures without parsing human-readable prose.

The error flow follows a structured path where Rust-level `git` and `gh` policy violations are mapped to specific exit codes (typically exit code 2) and encapsulated in JSON envelopes for consumption by the Python orchestration layer. This ensures that safety-sensitive rejections—such as blocked merge attempts or bare force pushes—are treated as authoritative stops.

Sources: [crates/wh-core/src/error.rs](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/error.rs), [AGENTS.md:154-170](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh/src/main.rs:115-120](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs)

## Core Error Architecture
The project utilizes a `Result<T, Error>` pattern in Rust and custom Exception classes in Python to manage lifecycle failures. The Rust core serves as the authoritative safety layer, while Python manages higher-level orchestration logic and human-readable reporting.

### Layered Responsibility
| Layer | Error Responsibility | Enforcement Level |
| :--- | :--- | :--- |
| **Rust Core (`wh-core`)** | Hard safety stops (merge blocks, path escapes, git allowlist). | Mandatory / Binary |
| **Rust CLI (`wh`)** | Argument validation, JSON envelope serialization, exit code mapping. | Application |
| **Python Orchestrator** | Policy enforcement (fix budgets), stack ordering, and `wh` output parsing. | Orchestration |

Sources: [AGENTS.md:143-152](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/error.rs:13-33](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/error.rs)

### Cross-Layer Data Flow
The following diagram illustrates how a policy violation in the Rust core is propagated back to the user or agent.

```mermaid
flowchart TD
    A[Agent Command] --> B[Python Bridge]
    B --> C[wh CLI Subprocess]
    C --> D{wh-core Policy Check}
    D -- Violation --> E[PolicyViolation Error]
    D -- Valid --> F[Git/gh Execution]
    E --> G[JSON Envelope Response]
    G --> H[Python PolicyError Exception]
    H --> I[Human/Agent Report]
```
The transition from Rust to Python relies on a versioned JSON contract where `ok: false` is accompanied by a structured `error` object containing a `code` and `message`.
Sources: [crates/wh/src/main.rs:260-280](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs), [AGENTS.md:200-210](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Rust Core Errors (`wh-core`)
Rust errors are defined in `crates/wh-core/src/error.rs` as a specialized enum that handles I/O, Git command failures, and specific safety policy violations.

### Policy Violation Codes
Policy rejections use machine-readable codes defined in `PolicyCode`. These are essential for the Python layer to distinguish between transient I/O errors and permanent safety rejections.

| Policy Code | Description |
| :--- | :--- |
| `SUBCOMMAND_NOT_ALLOWED` | The git/gh subcommand is not on the allowlist. |
| `BARE_FORCE_PUSH` | Bare `--force` or `-f` was used instead of `--force-with-lease`. |
| `MERGE_BLOCKED` | A merge subcommand or `gh pr merge` was attempted. |
| `BRANCH_MISMATCH` | Current branch does not match the expected job branch. |
| `GIT_DIR_UNAVAILABLE` | Git directory could not be resolved. |
| `PATH_NOT_ALLOWED` | A path is outside the allowed sandbox. |

Sources: [crates/wh-core/src/error.rs:36-54](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/error.rs), [crates/wh-core/src/git_safe.rs:36-70](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

### Sandbox and Path Rejection
Rust enforces path safety through `SandboxViolation` and `InvalidSegment` errors. This prevents directory traversal attacks by ensuring that all worktree paths are derived correctly under the configured base.
Sources: [crates/wh-core/src/error.rs:15-25](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/error.rs)

```mermaid
classDiagram
    class Error {
        <<enum>>
        InvalidSegment
        SandboxViolation
        Io
        GitCommand
        PolicyViolation
    }
    class PolicyCode {
        <<enum>>
        SubcommandNotAllowed
        BareForcePush
        MergeBlocked
        BranchMismatch
        PathNotAllowed
    }
    Error *-- PolicyCode : contains
```
Sources: [crates/wh-core/src/error.rs:13-54](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/error.rs)

## Python Orchestration Errors
In the Python layer, rejections from the Rust binary are translated into specific exception types. The orchestrator also implements its own "Soft Policy" constraints that are not enforced at the Rust binary level but are critical for agent management.

### Orchestrator Exceptions
- **`IssueToPrError`**: Raised during the lifecycle of converting an issue to a PR (e.g., git push failure or `gh pr create` timeout).
- **`WhProcessError`**: Triggered when the `wh` binary returns a non-zero exit code (other than 2).
- **`PolicyError`**: Triggered when Rust returns exit code 2, indicating a specific `PolicyViolation`.
- **`WhBinaryNotFoundError`**: Raised if the `wh` binary is missing from `PATH` or `WH_BIN`.

Sources: [python/src/worktrees_hives/issue_to_pr.py:88-94](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py), [REVIEW.md:52-56](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

### Fix Budget Enforcement
Python enforces a "Fix Cap" where a maximum of 3 code-fix commits are allowed per PR per babysit cycle. If this budget is exceeded, the orchestrator stops committing and reports the state as "Blocked" or "At Cap".
Sources: [AGENTS.md:57-67](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/issue_to_pr.py:270-280](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

## Status and Lifecycle Errors
Job lifecycle states are tracked via `ProcessState` and reported to the orchestrator. If a job fails, the `JobStatus` struct includes the `last_error` message.

### Job Lifecycle States
| State | Description |
| :--- | :--- |
| `Pending` | Job created but not started. |
| `Running` | Job is actively executing. |
| `Completed` | Job finished successfully. |
| `Failed` | Job terminated with an error (error details in `last_error`). |
| `Cancelled` | Job was manually cancelled. |

Sources: [crates/wh-core/src/status.rs:12-25](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/status.rs), [crates/wh-core/src/status.rs:64-85](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/status.rs)

### JSON Error Envelope Structure
When `wh` is invoked with `--json`, error responses follow this schema:
```json
{
  "ok": false,
  "schema_version": 1,
  "command": "worktree.create",
  "data": {},
  "error": {
    "code": "BRANCH_MISMATCH",
    "message": "current branch 'main' does not match expected 'feature/fix'"
  }
}
```
Sources: [crates/wh-core/src/status.rs:98-112](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/status.rs), [crates/wh/src/main.rs:270-290](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs)

## Conclusion
The Error Handling Matrix ensures safety by placing hard stops in Rust while allowing Python to handle complex orchestration logic. By categorizing failures into structured policy codes and job states, `worktrees-hives` provides a robust framework for agents to operate within strict safety boundaries, ensuring that every error is actionable and traceable.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
