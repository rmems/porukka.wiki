<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-ci-monitoring mirrored_by=Grok Build: Grok 4.5 (high) -->

# CI Monitoring & Taxonomy

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [python/src/worktrees\_hives/ci\_taxonomy.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/ci_taxonomy.py)
- [python/src/worktrees\_hives/babysit.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/babysit.py)
- [python/tests/test\_ci\_taxonomy.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_ci_taxonomy.py)
- [python/tests/test\_babysit.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_babysit.py)
- [python/src/worktrees\_hives/\_\_init\_\_.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/__init__.py)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [SKILL.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
</details>

# CI Monitoring & Taxonomy

The **CI Monitoring & Taxonomy** system within `worktrees-hives` provides a robust framework for interpreting Continuous Integration (CI) results on GitHub Pull Requests. It serves as the "eyes" of the orchestrator's babysit loop, allowing agents to distinguish between fixable test failures, transient infrastructure timeouts, and external third-party reports that require human intervention.

By classifying CI checks into specific classes (A, B, or C), the system determines which safety policies and automated recovery actions—such as rerunning a timed-out job or committing a code fix—are appropriate for a given failure.

Sources: [python/src/worktrees_hives/babysit.py:1-20](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [python/src/worktrees_hives/ci_taxonomy.py](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/ci_taxonomy.py)

## CI Monitoring Architecture

The monitoring logic is primarily housed in the `babysit` module. It uses the GitHub CLI (`gh`) to fetch real-time data about Pull Request status and CI check runs. The system transforms raw JSON data from GitHub into structured models like `CheckRun` and `PRState` to drive the decision-making engine.

```mermaid
flowchart TD
    A[Babysit Cycle Start] --> B[Fetch PR Status]
    B --> C[Fetch CI Check Runs]
    C --> D[Classify PR State]
    D --> E{Actionable?}
    E -- Yes --> F[Apply Fix/Rerun Policy]
    E -- No --> G[Report to Human]
    F --> H[Update PR]
    G --> I[Cycle End]
    H --> I
```
The diagram shows the high-level flow of the babysit cycle where CI data is fetched and classified before any action is taken.

Sources: [python/src/worktrees_hives/babysit.py:465-500](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [python/tests/test_babysit.py:270-300](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_babysit.py)

### Key Components

| Component | Description |
| :--- | :--- |
| `fetch_pr_status` | Retrieves metadata like mergeability, review decisions, and current head OID. |
| `fetch_pr_checks` | Aggregates CI check results including name, state, conclusion, and links. |
| `classify_pr` | Maps raw GitHub states (e.g., `DIRTY`, `BLOCKED`, `SUCCESS`) to high-level `PRState` enums. |
| `BabysitCycle` | The main orchestrator that executes a check-and-fix loop for a single PR. |

Sources: [python/src/worktrees_hives/babysit.py:205-250](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [python/src/worktrees_hives/babysit.py:410-450](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Check Taxonomy and Classification

The project implements a "CI Taxonomy" to handle the diversity of GitHub check runs. Each check is assigned a `CheckClass` based on its name, workflow name, or description.

### Taxonomy Classes

*   **Class A (Owned CI):** Internal test suites (e.g., "CI / test", "Rust / check"). These are considered "owned" by the project. Policies allow fixing source code and rerunning these jobs on timeout.
*   **Class B (Static Analysis):** Third-party analysis tools like Codacy, SonarCloud, or DeepSource. Agents can attempt code fixes for these but generally cannot trigger reruns via the `gh` CLI.
*   **Class C (External Reports):** Tools like Dependabot, Renovate, or Snyk. These are treated as "Report Only" and typically result in a residual blocker for a human.

Sources: [python/tests/test_ci_taxonomy.py:86-160](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_ci_taxonomy.py), [python/src/worktrees_hives/ci_taxonomy.py](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/ci_taxonomy.py)

```mermaid
classDiagram
    class CheckEntry {
        +String name
        +String workflow_name
        +CheckConclusion conclusion
        +int run_id
    }
    class ClassifiedCheck {
        +CheckClass check_class
        +HashSet policies
    }
    class Policy {
        <<enumeration>>
        FIX_SOURCE
        RERUN
        REPORT_ONLY
        REPLY_WITH_SHA
    }
    CheckEntry --> ClassifiedCheck : classified by classify_check()
    ClassifiedCheck o-- Policy
```
This diagram illustrates the relationship between a raw `CheckEntry`, its classification, and the resulting `Policy` objects that govern agent behavior.

Sources: [python/src/worktrees_hives/ci_taxonomy.py](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/ci_taxonomy.py), [python/tests/test_ci_taxonomy.py:10-50](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_ci_taxonomy.py)

## PR Health States

The system uses the `PRState` enum to summarize the overall health of a Pull Request after evaluating all CI checks and merge statuses.

### PR State Mappings

| PRState | Description |
| :--- | :--- |
| `HEALTHY` | All checks passed, mergeable, and approved (if required). |
| `CI_FAILED` | At least one check has a failure conclusion (e.g., `FAILURE`, `ERROR`, `TIMED_OUT`). |
| `PENDING_CI` | Checks are still `IN_PROGRESS`, `QUEUED`, or `EXPECTED`. |
| `CONFLICTING` | The branch has merge conflicts with the base (marked as `DIRTY` by GitHub). |
| `BEHIND` | The branch is healthy but needs a rebase/update from the base branch. |
| `UNRESOLVED_THREADS` | CI is passing, but review comments remain open and actionable. |

Sources: [python/src/worktrees_hives/babysit.py:80-105](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [python/src/worktrees_hives/babysit.py:365-400](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Safety Invariants and Fix Budgets

The CI monitoring system enforces strict safety guardrails defined in the project's core architecture.

1.  **Never-Merge Invariant:** No component of the CI monitoring system is permitted to invoke `gh pr merge` or any automated merge API. If a PR is ready, it is reported as `HEALTHY`, but the final merge remains a human decision.
2.  **Code-Fix Cap:** An agent is limited to a maximum of **3 code-fix commits** per PR per babysit cycle. If the cap is reached and CI still fails, the system reports residual blockers and stops committing.
3.  **Attribution:** Every action taken in response to a CI failure (e.g., a code fix or a reply to a review thread) must include agent identification and the commit SHA.

```mermaid
sequenceDiagram
    participant B as BabysitCycle
    participant T as CI Taxonomy
    participant G as GitHub API
    B->>G: Fetch PR Checks
    G-->>B: Raw JSON Output
    B->>T: classify_checks(raw_json)
    T-->>B: ClassificationReport
    Note over B: Check Fix Cap (Used: 2/3)
    B->>B: Identify Fixable Failures
    alt At Cap
        B->>G: Post Residual Blocker Comment
    else Under Cap
        B->>B: Invoke Fix Handler
    end
```
The sequence shows how the babysit cycle interacts with the taxonomy and enforces the fix budget before attempting a repair.

Sources: [AGENTS.md:15-60](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:20-50](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [python/src/worktrees_hives/babysit.py:440-460](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Action Selection Logic

The taxonomy determines not just *what* happened, but *how* to respond. 

*   **Rerun Logic:** Only checks with the `RERUN` policy (mostly Class A) that failed with a `TIMED_OUT` or `CANCELLED` conclusion are eligible for automated reruns.
*   **Fix Logic:** Checks with the `FIX_SOURCE` policy trigger the `fix_handler` if the agent is under the fix budget.
*   **Residual Reporting:** If a failure occurs in a Class C check, or if the fix cap is reached, the system appends the failure name to a `residual_blockers` list.

Sources: [python/src/worktrees_hives/ci_taxonomy.py](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/ci_taxonomy.py), [python/tests/test_ci_taxonomy.py:220-250](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_ci_taxonomy.py), [python/src/worktrees_hives/babysit.py:530-560](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Summary

CI Monitoring & Taxonomy acts as the critical intelligence layer of the `worktrees-hives` orchestrator. By systematically classifying GitHub check runs into Classes A, B, and C, the project ensures that automated agents act safely and effectively. It maintains a strict "never-merge" policy and a finite fix budget to ensure that human developers remain in control of the codebase's final state.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
