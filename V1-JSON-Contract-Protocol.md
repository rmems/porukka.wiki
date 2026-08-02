<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-json-contract mirrored_by=Grok Build: Grok 4.5 (high) -->

# V1 JSON Contract Protocol

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [crates/wh-core/src/contract.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/contract.rs)
- [python/src/worktrees_hives/__init__.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/__init__.py)
- [crates/wh-core/src/status.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/status.rs)
- [crates/wh/src/main.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh/src/main.rs)
- [python/tests/test_bridge.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_bridge.py)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
</details>

# V1 JSON Contract Protocol

## Introduction

The V1 JSON Contract Protocol serves as the standardized communication interface between the Python orchestrator and the Rust safety core in the `worktrees-hives` project. It facilitates a versioned, machine-readable boundary that allows the two components to evolve independently without sharing an in-process ABI. The protocol ensures that the Python layer can discover, partition, and drive worker loops while the Rust layer enforces hard safety boundaries and supervises subprocesses.

Sources: [AGENTS.md:126-130](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:27-31](https://github.com/rmems/worktree-hive/blob/main/README.md)

This CLI-first protocol utilizes JSON envelopes for all standard output when the `--json` flag is enabled. The primary objective is to maintain a stable cross-language boundary where Rust provides performance and safety enforcement, while Python handles orchestration policy and agent glue.

Sources: [README.md:20-25](https://github.com/rmems/worktree-hive/blob/main/README.md), [crates/wh/src/main.rs:13-15](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs)

## Core Envelope Structure

The protocol is built around a consistent JSON envelope that wraps all responses from the Rust `wh` binary. This structure allows the Python `WhClient` to validate responses and handle success or failure states uniformly.

### JSON Response Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `ok` | Boolean | Indicates if the command completed successfully. |
| `schema_version` | Integer | The version of the envelope schema (currently `1`). |
| `command` | String | A machine-readable identifier for the executed command. |
| `data` | Object | The command-specific payload. |
| `error` | Object/Null | A structured error payload, or `null` if the command succeeded. |

Sources: [crates/wh-core/src/contract.rs:25-36](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/contract.rs), [python/tests/test_bridge.py:126-132](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_bridge.py)

### Success and Error States

A successful response must have `ok` set to `true` and the `error` field must be explicitly `null`. Conversely, an error response has `ok` set to `false` and includes a structured `ErrorData` object.

```json
{
  "ok": true,
  "schema_version": 1,
  "command": "cli.bootstrap",
  "data": {},
  "error": null
}
```
Sources: [crates/wh-core/src/contract.rs:43-51](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/contract.rs), [python/tests/test_bridge.py:276-284](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_bridge.py)

## Data Flow and Architecture

The protocol enables a strictly layered architecture where intent flows from agents to Python, and validated execution commands flow from Python to Rust.

```mermaid
flowchart TD
    subgraph PythonLayer [Python Orchestrator]
        A[Agent Intent] --> B[WhClient]
    end
    subgraph RustLayer [Rust Core]
        B -- "JSON Envelope (v1)" --> C[wh CLI]
        C --> D[wh-core Safety Layer]
    end
    subgraph External [External Tools]
        D --> E[git / gh / OS]
    end
```
Sources: [AGENTS.md:105-115](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:12-18](https://github.com/rmems/worktree-hive/blob/main/README.md)

### Error Classification
Errors are categorized to allow machine classification by the Python orchestrator. The `ErrorData` object contains a stable `code` and a human-readable `message`.

| Error Field | Description |
| :--- | :--- |
| `code` | Stable error code for machine classification (e.g., `STATE_LOAD_FAILED`). |
| `message` | Human-readable summary of the error. |

Sources: [crates/wh-core/src/contract.rs:16-22](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/contract.rs), [crates/wh-core/src/status.rs:90-94](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/status.rs)

## Command-Specific Payloads

Different modules within the system utilize specific data structures within the `data` field of the envelope.

### Status and Job Reporting
The `status` and `jobs` commands return a list of active job statuses, providing visibility into the lifecycle of worker processes.

```mermaid
classDiagram
    class Response {
        +bool ok
        +u8 schema_version
        +string command
        +JobsData data
        +ErrorData error
    }
    class JobsData {
        +List~JobStatus~ jobs
    }
    class JobStatus {
        +string job_id
        +string owner
        +string repo
        +u64 issue_number
        +string worktree_path
        +string branch
        +ProcessState process_state
        +CiClass ci_class
    }
    Response *-- JobsData
    JobsData *-- JobStatus
```
Sources: [crates/wh-core/src/status.rs:56-81](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/status.rs)

### Worktree Lifecycle
Commands under the `worktree` subcommand return details regarding the creation, listing, or removal of isolated git worktrees.

| Command | `data` Fields | Description |
| :--- | :--- | :--- |
| `worktree.create` | `path`, `branch`, `repo_root` | Details of the newly created isolated worktree. |
| `worktree.list` | `worktrees` (Array) | A list of all active worktree paths and their branches. |
| `worktree.remove` | `removed` (Path) | Confirmation of the removed worktree path. |

Sources: [crates/wh/src/main.rs:114-159](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs)

## Safety and Validation Invariants

The V1 Protocol is the vehicle for enforcing hard safety rules defined in the Rust core. Rust rejects any commands that violate these policies, returning a structured error with a specific exit code.

1.  **Never Merge**: Automated merge operations (e.g., `gh pr merge`) are blocked at the protocol level.
2.  **Force Push Restrictions**: Only `--force-with-lease` is permitted; bare `--force` or `-f` are rejected.
3.  **Branch Verification**: Mutating operations must verify the expected branch name before execution.
4.  **Path Sandboxing**: Operations must remain within the configured worktree base path.

Sources: [AGENTS.md:15-32](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:38-46](https://github.com/rmems/worktree-hive/blob/main/README.md), [crates/wh/src/main.rs:104-107](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs)

### Exit Code Mapping
The `wh` binary uses specific exit codes to signal different types of failures to the Python layer:
- **Exit Code 0**: Success. The JSON envelope contains the result.
- **Exit Code 2**: Policy Violation. A hard safety stop was triggered in `wh-core`.
- **Exit Code 1**: General failure or supervised process error.

Sources: [crates/wh/src/main.rs:97-108](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs), [python/tests/test_bridge.py:461-468](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_bridge.py)

## Summary

The V1 JSON Contract Protocol provides a robust, safety-oriented bridge between the high-level orchestration logic in Python and the low-level execution core in Rust. By utilizing structured JSON envelopes and stable error codes, it ensures that all operations are transparent, machine-readable, and strictly governed by the repository's safety invariants. This foundation allows for the secure deployment of AI agents to manage complex git workflows across multiple platforms.

Sources: [AGENTS.md:117-124](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:20-25](https://github.com/rmems/worktree-hive/blob/main/README.md)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
