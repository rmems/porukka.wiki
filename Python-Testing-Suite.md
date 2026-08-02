<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-python-testing mirrored_by=Grok Build: Grok 4.5 (high) -->

# Python Testing Suite

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [python/pyproject.toml](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/pyproject.toml)
- [python/tests/test_issue_to_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_issue_to_pr.py)
- [python/tests/test_babysit.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_babysit.py)
- [python/tests/test_discover.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_discover.py)
- [python/tests/test_watchlist.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_watchlist.py)
- [python/tests/test_bridge.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_bridge.py)
- [python/tests/test_ci_taxonomy.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_ci_taxonomy.py)
- [python/tests/test_claim.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_claim.py)

</details>

# Python Testing Suite

The Python Testing Suite for `worktrees-hives` provides a robust validation framework for the project's orchestration logic. It ensures that the high-level policies—including repository discovery, PR babysitting, and issue-to-PR workflows—behave correctly while maintaining strict safety invariants. The suite is built using `pytest` and relies heavily on mocking to simulate interactions with the GitHub CLI (`gh`), Git, and the Rust-based `wh` binary core.

The suite is designed to enforce critical project rules, such as the **never-merge** policy and the three-code-fix-commit budget per PR per cycle. By isolating orchestration logic from the underlying system mutations (which are handled by the Rust core), the tests can verify complex multi-platform behavior in a controlled, local environment.

Sources: [python/pyproject.toml](https://github.com/rmems/worktree-hive/blob/main/python/pyproject.toml), [python/tests/test_babysit.py:12-20](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_babysit.py), [python/tests/test_issue_to_pr.py:461-465](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_issue_to_pr.py)

## Framework and Configuration

The testing infrastructure is managed via `pyproject.toml`, utilizing `pytest` as the primary test runner. The environment is configured to support asynchronous testing through `pytest-asyncio` and enforces strict type checking via `mypy`.

### Key Dependencies

| Dependency | Purpose |
| :--- | :--- |
| `pytest` | Core testing framework for unit and integration tests. |
| `pytest-asyncio` | Support for testing asynchronous orchestration logic. |
| `ruff` | Linting and code style enforcement. |
| `mypy` | Strict static type checking for the testing suite and source. |

Sources: [python/pyproject.toml:34-45](https://github.com/rmems/worktree-hive/blob/main/python/pyproject.toml)

### Test Discovery and Execution
The suite is structured to find tests within the `python/tests` directory. The `pythonpath` is explicitly set to include the `src` directory to ensure the `worktrees_hives` package is importable during test runs.

```mermaid
flowchart TD
    PyProject[pyproject.toml] --> Pytest[pytest]
    Pytest --> Discovery[Scan python/tests/]
    Discovery --> UnitTests[Unit Tests]
    Discovery --> MockTests[Subprocess Mocking]
    UnitTests --> Bridge[test_bridge.py]
    UnitTests --> Taxonomy[test_ci_taxonomy.py]
    MockTests --> Babysit[test_babysit.py]
    MockTests --> DiscoveryTest[test_discover.py]
```
Sources: [python/pyproject.toml:57-61](https://github.com/rmems/worktree-hive/blob/main/python/pyproject.toml)

## Mocking and Subprocess Isolation

A significant portion of the testing suite focuses on mocking external binary calls. Since the Python layer acts as an orchestrator, it frequently invokes the `wh` Rust binary and the `gh` CLI.

### Bridge and Binary Mocking
Tests in `test_bridge.py` and `test_claim.py` verify that the Python `WhClient` correctly wraps subprocess calls. These tests use `unittest.mock` to simulate successful JSON responses and various failure modes, including:
*   **WhBinaryNotFoundError:** Simulates a missing `wh` binary in the `PATH` or `WH_BIN` environment.
*   **WhProcessError:** Simulates non-zero exit codes (e.g., exit code 2 for policy violations).
*   **WhSchemaError:** Verifies that the client rejects malformed JSON envelopes from the binary.

Sources: [python/tests/test_bridge.py:190-230](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_bridge.py), [python/tests/test_claim.py:155-165](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_claim.py)

### GitHub CLI Mocking
In modules like `test_babysit.py` and `test_discover.py`, the `gh` command is mocked to simulate GitHub API responses. This allows the suite to test complex PR states (MERGED, CONFLICTING, BEHIND) and GraphQL pagination without actual network access.

```mermaid
sequenceDiagram
    participant Test as Test Case
    participant Babysit as BabysitCycle
    participant MockGH as Mock Subprocess (gh)
    
    Test->>Babysit: run()
    Babysit->>MockGH: gh pr view --json ...
    MockGH-->>Babysit: Return FAKE_SUCCESS_JSON
    Babysit->>Babysit: classify_pr()
    Babysit-->>Test: Return BabysitResult(state=HEALTHY)
```
Sources: [python/tests/test_babysit.py:46-70](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_babysit.py), [python/tests/test_discover.py:343-360](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_discover.py)

## Safety Invariant Verification

The testing suite acts as the primary enforcer of the project's safety guardrails. Specific test classes are dedicated to ensuring that orchestration logic cannot bypass hard safety stops.

### Never-Merge Enforcement
`test_issue_to_pr.py` contains structural guards to ensure that no command sequence includes forbidden merge operations.
*   **_is_forbidden_merge_cmd:** Scans command vectors to block `gh pr merge` and specific REST/GraphQL merge endpoints.
*   **Structural Verification:** Tests confirm that even metadata strings (like repo names or labels) containing the word "merge" do not trigger false positives, while actual merge commands are strictly blocked.

Sources: [python/tests/test_issue_to_pr.py:25-50](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_issue_to_pr.py)

### Fix Budgeting and Caps
The `BabysitCycle` tests verify the enforcement of the code-fix budget.
*   **Fix Cap:** Tests ensure that the orchestrator stops committing after 3 code-fix commits per PR per cycle.
*   **Attribution:** Every PR comment and commit message must be verified to contain agent identification and, after a fix, the pushed SHA.

Sources: [python/tests/test_babysit.py:488-525](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_babysit.py)

## Module-Specific Test Coverage

### Watchlist and Job State
Tests in `test_watchlist.py` ensure the durability and integrity of the job tracking system.
*   **Atomic Writes:** Verifies that the JSON state is written atomically to prevent corruption during concurrent access.
*   **Owner Allowlist:** Enforces that only repositories owned by users in the `WH_ALLOWED_OWNERS` list can be added to the watchlist.

Sources: [python/tests/test_watchlist.py:33-45](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_watchlist.py), [python/tests/test_watchlist.py:228-245](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_watchlist.py)

### CI Taxonomy and Classification
`test_ci_taxonomy.py` validates the logic used to categorize external CI checks.
*   **Class A/B/C Classification:** Verifies that different CI providers (e.g., GitHub Actions vs. Codacy) are mapped to the correct response policies (e.g., `FIX_SOURCE` vs `REPORT_ONLY`).
*   **Transient Failure Handling:** Ensures that timeouts trigger a `RERUN` policy while hard failures do not.

Sources: [python/tests/test_ci_taxonomy.py:108-140](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_ci_taxonomy.py), [python/tests/test_ci_taxonomy.py:220-240](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_ci_taxonomy.py)

### Discovery and Partitioning
`test_discover.py` focuses on the logic for finding eligible work.
*   **Truncation:** Ensures the system handles `DISCOVERY_ITEM_LIMIT` correctly, setting a truncated flag when too many issues are returned.
*   **Filtering:** Validates filtering issues by labels, milestones, and assignees.

Sources: [python/tests/test_discover.py:165-185](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_discover.py), [python/tests/test_discover.py:255-270](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_discover.py)

## Summary of Test Utilities

| Utility | File | Description |
| :--- | :--- | :--- |
| `_ok()` | `test_issue_to_pr.py` | Returns a MagicMock simulating a successful process exit (code 0). |
| `_make_pr_data()` | `test_babysit.py` | Generates a standard dictionary representing a GitHub PR state for mocking. |
| `_valid_envelope()` | `test_bridge.py` | Constructs a valid v1 JSON response envelope for `wh` binary mocking. |
| `_ensure_branch_ok()` | `test_issue_to_pr.py` | Simulates the git sequence for verifying and updating a local branch. |

Sources: [python/tests/test_issue_to_pr.py:79-81](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_issue_to_pr.py), [python/tests/test_babysit.py:53-65](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_babysit.py), [python/tests/test_bridge.py:107-116](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_bridge.py)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
