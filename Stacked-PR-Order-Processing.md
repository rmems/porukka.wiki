<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-stacked-prs mirrored_by=Grok Build: Grok 4.5 (high) -->

# Stacked PR Order Processing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [python/src/worktrees_hives/stacks.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/stacks.py)
- [python/tests/test_stacks.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_stacks.py)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
- [python/src/worktrees_hives/babysit.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/babysit.py)
- [python/src/worktrees_hives/watchlist.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/watchlist.py)
</details>

# Stacked PR Order Processing

Stacked PR Order Processing is a core orchestration logic within the `worktrees-hives` project that manages the sequence of operations for dependent Pull Requests. It ensures that agents process pull requests from the bottom of the stack (the base) upward to the tips. This bottom-up approach is a non-negotiable safety rule designed to maintain repository integrity and simplify conflict resolution.

The system detects stacks by walking the GitHub `baseRefName` and `headRefName` chains. It defers processing of child PRs if their parent PR is blocked by CI failures, merge conflicts, or other health issues. This logic is primarily implemented in the Python orchestration layer, leveraging the `wh` Rust core for hard safety enforcement.

Sources: [AGENTS.md:16](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/stacks.py:1-10](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/stacks.py), [python/src/worktrees_hives/babysit.py:16-20](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Stack Detection Architecture

The detection of stacked PRs relies on identifying relationships between PR branches within the same repository. A stack is formed when one PR's `head_ref` serves as the `base_ref` for another PR.

### Core Data Structures

The system uses several specialized classes to represent and manage stacks:

| Class | Description |
| :--- | :--- |
| `PRInfo` | Represents minimal PR metadata including number, head/base refs, and current `PRState`. |
| `StackMember` | Represents a PR's position in a specific stack (0 for bottom, incrementing for children). |
| `Stack` | A container for a connected chain of `StackMember` objects, identified by a unique `stack_id`. |
| `StackDetector` | The engine that performs API chain walks to group PRs into stacks or identify them as standalone. |

Sources: [python/src/worktrees_hives/stacks.py:38-120](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/stacks.py)

### Detection Logic Flow

The `StackDetector` groups PRs by repository and then builds parent/child maps. It identifies "base" PRs—those targeting the default branch or a ref not present in the current set—and traverses their children to assign stack positions.

```mermaid
graph TD
    Start[Load PRs from GitHub API] --> Group[Group by Owner/Repo]
    Group --> Map[Build HeadRef to PR Map]
    Map --> FindBase[Identify Base PRs: Parent=None]
    FindBase --> BFS[BFS Traversal from Base]
    BFS --> Assign[Assign StackPosition & Parent/Child IDs]
    Assign --> DetectCycle[Identify Cyclic Stacks]
    DetectCycle --> Final[Return List of Stacks]
```
The detector excludes default branch heads (e.g., `main`) as parent candidates to avoid misclassifying fork PRs that reuse common branch names.

Sources: [python/src/worktrees_hives/stacks.py:202-300](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/stacks.py)

## Processing and Scheduling

Scheduling decisions are based on the "Health" of the stack. A PR is only processable if every ancestor in its chain is considered healthy.

### Health and Blocking States

Stack health is tracked using the `PRState` enum. Certain states will "block" the processing of all descendant PRs in a stack.

*   **Healthy States:** `OPEN`, `MERGED`.
*   **Blocking States:** `CONFLICTING`, `CI_FAILED`, `BEHIND`, `BLOCKED`, `DRAFT`.

Sources: [python/src/worktrees_hives/stacks.py:26-35](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/stacks.py), [python/src/worktrees_hives/babysit.py:734-742](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

### Order of Operations

The `order_prs_bottom_up` function generates the final execution sequence. It prioritize stack members by their `stack_position` (bottom-up) before appending standalone PRs.

```mermaid
flowchart TD
    A[All Discovered PRs] --> B{Filter by Owner Allowlist}
    B --> C[Group into Stacks]
    C --> D[Identify Standalone PRs]
    D --> E[Sort Stacks by ID]
    E --> F[Process Stack Members by Position 0..N]
    F --> G{Is Ancestor Chain Healthy?}
    G -- Yes --> H[Add to Processable List]
    G -- No --> I[Skip/Defer Child PR]
    H --> J[Append Standalone PRs]
    J --> K[Final Processing Order]
```
Sources: [python/src/worktrees_hives/stacks.py:469-509](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/stacks.py), [python/tests/test_stacks.py:541-555](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_stacks.py)

## Babysitting and Residual Reporting

During a "babysit" cycle, the orchestrator monitors the stack status. If an earlier PR in a stack becomes blocked, the `babysit_multiple` function defers all subsequent children.

### Multi-PR Orchestration
When babysitting multiple PRs, the system maintains a `base_blocked_by` tracker. If a PR results in a blocking state (like `CI_FAILED`), the tracker is set, and all remaining PRs in the list are marked as `Deferred`.

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant B as BabysitCycle
    participant W as Watchlist
    
    O->>O: Sort PRs Bottom-Up
    loop For each PR in Stack
        O->>B: Run Cycle
        B-->>O: Return BabysitResult (State)
        alt State is Blocked
            O->>O: Set base_blocked_by = current_pr
            Note over O: Defer remaining PRs in stack
        else State is Healthy
            O->>W: Update Watchlist Status
        end
    end
```
Sources: [python/src/worktrees_hives/babysit.py:745-790](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [python/src/worktrees_hives/watchlist.py:417-434](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py)

### Fix Budgeting in Stacks
Each PR is limited to **3 code-fix commits** per babysit cycle. In the context of stacks, the `Watchlist` can track the `fix_count` for a specific PR cycle. If a PR has exhausted its budget but remains blocked, it is moved to a `blocked` category in the watchlist check.

Sources: [python/src/worktrees_hives/watchlist.py:382-415](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/watchlist.py), [AGENTS.md:52-60](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Implementation Details

### Stack Identification Key
PRs are uniquely identified and deduped using a case-normalized key format: `owner/repo#number`. This prevents collisions in multi-repository environments where PR numbers might overlap.

```python
@property
def key(self) -> str:
    """Unique key for dedup/health: owner/repo#number (case-normalized)."""
    return f"{self.owner.casefold()}/{self.repo.casefold()}#{self.number}"
```
Sources: [python/src/worktrees_hives/stacks.py:59-62](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/stacks.py), [python/tests/test_stacks.py:596-610](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_stacks.py)

### Ancestor Validation
The `_is_ancestor_chain_healthy` method performs a recursive walk from a given PR number back to the stack base. If any parent along the path is not `OPEN` or `MERGED`, the entire branch of the stack is considered unprocessable.

Sources: [python/src/worktrees_hives/stacks.py:145-167](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/stacks.py)

## Summary
Stacked PR Order Processing ensures that the `worktrees-hives` agent operates with a "base-first" strategy. By detecting branch dependencies and enforcing a strict bottom-up processing order, the system prevents agents from attempting to fix child PRs that are logically blocked by their parents. This architecture, combined with a strict fix budget and health-based scheduling, provides a stable foundation for automated PR management.

Sources: [python/src/worktrees_hives/stacks.py:1-10](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/stacks.py), [REVIEW.md:12-14](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
