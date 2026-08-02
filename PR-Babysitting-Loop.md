<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-babysit mirrored_by=Grok Build: Grok 4.5 (high) -->

# PR Babysitting Loop

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [python/src/worktrees_hives/babysit.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/babysit.py)
- [python/tests/test_babysit.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_babysit.py)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
- [SKILL.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
- [python/src/worktrees_hives/__init__.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/__init__.py)
</details>

# PR Babysitting Loop

The PR Babysitting Loop is a core orchestration pattern in the `worktrees-hives` project designed to monitor Pull Request (PR) health, resolve CI failures, and address review feedback through automated agent cycles. It generalizes the single-repo babysitting skill into a callable Python module that handles multi-repo environments in parallel while adhering to strict safety invariants.

The loop serves as the primary mechanism for moving a PR from an initial state to a "merge-ready" status, although the project explicitly prohibits agents from performing the final merge. It operates within a hybrid architecture where Python handles high-level policy and orchestration, while a Rust core enforces hard safety boundaries regarding git operations and sandboxing.

Sources: [python/src/worktrees_hives/babysit.py:1-18](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [AGENTS.md:200-220](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:1-15](https://github.com/rmems/worktree-hive/blob/main/README.md)

## Core Safety Invariants

The babysitting loop is governed by non-negotiable safety rules enforced across the agent skill, Python orchestrator, and Rust core layers. These rules prevent destructive git operations and maintain human control over the repository lifecycle.

*   **Never Merge:** Agents are strictly forbidden from merging PRs via CLI (`gh pr merge`), API, or auto-merge features. A human must always make the final merge decision.
*   **Fix Budget:** Each PR is limited to a maximum of **3 code-fix commits** per babysit cycle to prevent infinite loops or excessive churn.
*   **Force-Push Policy:** Only `git push --force-with-lease` is permitted, and only for rebasing an agent's own assigned branch. Bare `--force` or `-f` is strictly denied.
*   **Attribution:** Every PR comment and commit message must include agent identification and the relevant commit SHA after a fix.

Sources: [AGENTS.md:15-55](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:20-55](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [python/src/worktrees_hives/babysit.py:25-30](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Architecture and Data Flow

The babysitting loop functions as a state machine that transitions through fetching status, classifying health, and applying fixes. The following diagram illustrates the lifecycle of a single babysit cycle.

```mermaid
flowchart TD
    Start([Start Cycle]) --> FetchStatus[Fetch PR Status & Metadata]
    FetchStatus --> Classify[Classify PR State]
    Classify -- Merged/Closed --> End([End Cycle])
    Classify -- Blocked/Conflicting --> Report[Record Residual Blockers]
    Classify -- Open --> FetchCI[Fetch CI Check Runs]
    FetchCI --> FetchThreads[Fetch Review Threads]
    FetchThreads --> Decision{Fix Required?}
    Decision -- Yes & Under Cap --> ApplyFix[Invoke Fix Handler]
    ApplyFix --> Push[Push --force-with-lease]
    Push --> Reply[Post Review Reply + SHA]
    Reply --> Resolve[Resolve Thread]
    Decision -- Yes & At Cap --> CapComment[Post Residual Summary]
    Decision -- No --> FinalReport[Generate BabysitResult]
    Resolve --> FinalReport
    CapComment --> FinalReport
    Report --> FinalReport
    FinalReport --> End
```
The workflow ensures that CI failures and review threads are addressed sequentially, respecting the global fix budget.
Sources: [python/src/worktrees_hives/babysit.py:530-680](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [AGENTS.md:245-265](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### PR State Classification
The loop uses a classification engine to determine the health of a PR based on data retrieved from the GitHub CLI (`gh`).

| PR State | Description |
| :--- | :--- |
| `HEALTHY` | All required CI passed, no unresolved threads, no conflicts. |
| `PENDING_CI` | GitHub is still computing mergeability or checks are in progress. |
| `CI_FAILED` | One or more required CI checks have failed. |
| `CHANGES_REQUESTED` | A reviewer has explicitly requested changes. |
| `UNRESOLVED_THREADS` | Actionable conversation threads remain open. |
| `CONFLICTING` | The branch has merge conflicts with the base. |
| `BEHIND` | The branch is out of date with the base but has no conflicts. |
| `BLOCKED` | Merge is prevented by branch protection or repository rules. |

Sources: [python/src/worktrees_hives/babysit.py:75-103](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [python/src/worktrees_hives/babysit.py:465-520](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Implementation Details

### BabysitCycle Class
The `BabysitCycle` class in `babysit.py` is the primary orchestrator for a single PR. It enforces the `max_fixes` limit (defaulting to 3) and requires an `allowed_owners` list to prevent unauthorized mutations.

```python
@dataclass
class BabysitCycle:
    owner: str
    repo: str
    pr_number: int
    attribution: str = DEFAULT_ATTRIBUTION
    max_fixes: int = MAX_FIX_COMMITS_PER_CYCLE
    fix_handler: Callable[[ReviewThread], str | list[str] | None] | None = None
    allowed_owners: frozenset[str] | None = None
```
Sources: [python/src/worktrees_hives/babysit.py:530-550](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

### Actionability Check
Before applying a fix, the loop evaluates review threads to determine if they are "actionable." It scans the combined body of a thread for keywords such as "fix", "update", "typo", or "bug". If the fix budget is exhausted, the loop transitions from `FIX_AND_REPLY` to `REPLY_ONLY`, informing the reviewer that the budget has been reached.

Sources: [python/src/worktrees_hives/babysit.py:726-758](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

### Multi-PR Orchestration (Stacks)
The `babysit_multiple` function handles multiple PRs in a single repository. It processes PRs in **bottom-up stack order**. If a base PR is blocked (e.g., CI failure or conflicts), subsequent children in the stack are deferred to prevent working on unstable foundations.

```mermaid
sequenceDiagram
    participant Orch as Orchestrator
    participant PR1 as PR #1 (Base)
    participant PR2 as PR #2 (Child)
    
    Orch->>PR1: Run Babysit Cycle
    PR1-->>Orch: Result (CI_FAILED)
    Note over Orch: Base is blocked
    Orch->>PR2: Defer (Earlier PR blocked)
    PR2-->>Orch: Result (UNKNOWN/Deferred)
```
Sources: [python/src/worktrees_hives/babysit.py:800-845](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [AGENTS.md:30-35](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Data Models Summary

Key data structures used to track state within the loop:

| Data Structure | Purpose | Key Fields |
| :--- | :--- | :--- |
| `CheckRun` | Represents a single CI job status. | `name`, `state`, `conclusion`, `is_failure` |
| `ReviewThread` | Represents a GitHub review conversation. | `thread_id`, `comments`, `path`, `is_actionable` |
| `BabysitResult` | Summarizes the outcome of a cycle. | `state`, `fix_commits_used`, `residual_blockers` |

Sources: [python/src/worktrees_hives/babysit.py:115-200](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Conclusion
The PR Babysitting Loop provides a structured, safe, and policy-driven approach to automated PR maintenance. By combining rigid safety invariants (never-merge, fix caps) with stacked-PR awareness, it ensures that agents contribute constructively without manual intervention, while keeping humans as the final authority for repository changes.

Sources: [REVIEW.md:5-20](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md), [AGENTS.md:200-215](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
