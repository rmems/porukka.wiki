<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-python-bridge mirrored_by=Grok Build: Grok 4.5 (high) -->

# Python-Rust Subprocess Bridge

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [python/src/worktrees\_hives/bridge.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/bridge.py)
- [python/tests/test\_bridge.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_bridge.py)
- [python/src/worktrees\_hives/issue\_to\_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
- [python/src/worktrees\_hives/\_\_init\_\_.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/__init__.py)
</details>

# Python-Rust Subprocess Bridge

The Python-Rust Subprocess Bridge serves as the critical communication layer between the high-level Python orchestration policy and the low-level Rust safety core. This hybrid architecture ensures that while Python manages complex agent coordination and reporting, the Rust `wh` binary enforces non-negotiable safety invariants such as path sandboxing, branch verification, and the prohibition of automated merges.

Sources: [README.md:14-25](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:162-178](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

The bridge is designed as a "CLI-first" interface, utilizing versioned JSON envelopes for data exchange rather than in-process ABI sharing (like PyO3). This decoupling allows both the Python orchestrator and the Rust core to evolve independently while maintaining a stable contract.

Sources: [README.md:43-46](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:183-186](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Architecture and Data Flow

The bridge operates by having the Python `worktrees_hives` package invoke the Rust `wh` binary as a subprocess. The interaction follows a strict request-response pattern where input is passed via command-line arguments and output is captured as structured JSON.

### Execution Flow
1.  **Intent:** A Python module (e.g., `IssueToPr`) determines a needed action, such as creating a worktree.
2.  **Invocation:** The `WhClient` resolves the path to the `wh` binary and executes it with the `--json` flag.
3.  **Safety Enforcement:** The Rust binary validates the command against hard safety stops (e.g., ensuring no `gh pr merge` is called).
4.  **Response:** Rust emits a JSON envelope to `stdout`.
5.  **Parsing:** Python parses the JSON, validates the schema version, and maps any errors to native Python exceptions.

Sources: [README.md:18-30](https://github.com/rmems/worktree-hive/blob/main/README.md), [python/tests/test_bridge.py:280-300](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_bridge.py), [python/src/worktrees_hives/issue_to_pr.py:157-175](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

```mermaid
graph TD
    Agent[Agent Skill] --> Python[Python Orchestrator]
    Python --> Bridge[WhClient Bridge]
    Bridge -- "Subprocess Call (--json)" --> Rust[Rust CLI 'wh']
    Rust -- "Safety Checks" --> Core[wh-core]
    Core -- "Safe Command" --> GitOS[Git / GitHub CLI / OS]
    Rust -- "JSON Envelope v1" --> Bridge
    Bridge -- "Response Object / Exception" --> Python
```
*The diagram illustrates the hierarchical enforcement layers where Python handles orchestration and Rust handles hard safety boundaries via the subprocess bridge.*

## Technical Components

### WhClient (Python)
The `WhClient` is the primary interface within the Python package for interacting with the Rust core. It handles binary discovery, subprocess execution, and JSON deserialization.

*   **Binary Resolution:** It searches for the `wh` binary using the `WH_BIN` environment variable or the system `PATH`. On Windows, it accounts for `PATHEXT` and common executable extensions.
*   **Execution Parameters:** Commands are executed using `subprocess.run` with `capture_output=True` and a configurable timeout (defaulting to 30 or 60 seconds depending on the operation).

Sources: [python/tests/test_bridge.py:21-95](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_bridge.py), [python/src/worktrees_hives/bridge.py](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/bridge.py), [python/src/worktrees_hives/issue_to_pr.py:257-270](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

### The v1 JSON Contract
Communication is strictly governed by the Version 1 (v1) JSON envelope. This structure ensures that Python can reliably interpret success or failure without parsing arbitrary string output.

| Field | Type | Description |
| :--- | :--- | :--- |
| `ok` | `boolean` | Indicates if the command succeeded at the functional level. |
| `schema_version` | `integer` | Must be `1` for the current contract. |
| `command` | `string` | The identifier of the executed command. |
| `data` | `object` | Payload containing results (only present/relevant if `ok` is true). |
| `error` | `object` | Contains `code` and `message` (required if `ok` is false). |

Sources: [README.md:43-46](https://github.com/rmems/worktree-hive/blob/main/README.md), [python/tests/test_bridge.py:105-135](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_bridge.py)

### Error Mapping and Exit Codes
The bridge distinguishes between process-level failures and policy-level rejections.

*   **Exit Code 0:** Successful execution; response is parsed from `stdout`.
*   **Exit Code 2:** Policy rejection (e.g., path escape or forbidden command). The `WhClient` maps these to a `PolicyError`, preserving the Rust-provided error code.
*   **Non-zero (Other):** General subprocess errors (e.g., binary not found, crash) result in a `WhProcessError`.

Sources: [REVIEW.md:60-75](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md), [python/tests/test_bridge.py:380-410](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_bridge.py)

```mermaid
sequenceDiagram
    participant P as Python (WhClient)
    participant S as Subprocess (wh)
    participant R as Rust Core

    P->>S: exec("worktree create", args...)
    S->>R: Validate Safety Policy
    alt Policy Violation
        R-->>S: Error (PathEscape)
        S-->>P: Exit 2 + JSON {ok:false, error: {...}}
        Note over P: Raise PolicyError
    else Policy Allowed
        R->>R: Execute Mutation
        R-->>S: Success Data
        S-->>P: Exit 0 + JSON {ok:true, data: {...}}
        Note over P: Return SuccessResponse
    end
```
*The sequence diagram shows the transition from Python intent to Rust enforcement, highlighting the exit code 2 path for policy rejections.*

## Safety and Security Constraints

The bridge is the primary enforcement mechanism for the project's safety invariants. It ensures that no "soft" policy from an LLM agent or a bug in Python logic can trigger an unsafe operation.

*   **Never-Merge Invariant:** The bridge (via Rust) must reject any `gh pr merge` or merge-related API calls.
*   **Force-Push Protection:** Bare `--force` or `-f` flags are blocked at the bridge; only `--force-with-lease` is permitted.
*   **Path Sandboxing:** The bridge validates that all worktree operations occur within the configured `WH_WORKTREE_BASE`.
*   **Branch Verification:** Mutating operations require an expected branch check immediately before execution to prevent time-of-check/time-of-use (TOCTOU) risks.

Sources: [README.md:52-64](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:12-40](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [REVIEW.md:40-55](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

## Conclusion
The Python-Rust Subprocess Bridge is the architectural anchor of the `worktrees-hives` project. By defining a rigid, versioned JSON contract and leveraging Rust's safety guarantees at the process boundary, it allows the system to remain flexible and orchestrator-agnostic while ensuring that automated agents operate within strict, non-negotiable guardrails.

Sources: [README.md:125-132](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:162-175](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
