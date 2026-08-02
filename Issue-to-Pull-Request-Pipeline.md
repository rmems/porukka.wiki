<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-issue-to-pr mirrored_by=Grok Build: Grok 4.5 (high) -->

# Issue to Pull Request Pipeline

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [python/src/worktrees\_hives/issue\_to\_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)
- [python/src/worktrees\_hives/babysit.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/babysit.py)
- [python/src/worktrees\_hives/discover.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/discover.py)
- [crates/wh-core/src/git\_safe.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/git_safe.rs)
- [crates/wh-core/src/worktree.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/worktree.rs)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
</details>

# Issue to Pull Request Pipeline

The Issue to Pull Request Pipeline is a coordinated workflow designed to transform GitHub issues into ready-to-review pull requests using isolated agent worktrees. The pipeline manages the full lifecycle from discovery and worktree allocation to branch pushing and PR creation, followed by an automated "babysitting" phase to monitor CI and resolve review threads.

A core tenet of this pipeline is the **Never-Merge Safety Invariant**: the system never auto-merges pull requests, ensuring that final merge decisions remain exclusively with human operators. The architecture utilizes a Python/Rust hybrid where Rust enforces hard safety boundaries (sandboxing, git validation) while Python handles high-level orchestration policy.
Sources: [python/src/worktrees\_hives/issue\_to\_pr.py:1-24](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py), [AGENTS.md:16-20](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:14-38](https://github.com/rmems/worktree-hive/blob/main/README.md)

## Workflow Architecture and Lifecycle

The pipeline follows a strict sequence of steps to ensure isolation and safety. It begins by creating an isolated worktree via the Rust `wh` core, coordinating changes with a worker agent, and finally utilizing the GitHub CLI (`gh`) to open the pull request.

### Pipeline Stages
1.  **Discovery**: Identifying eligible issues under a configured owner allowlist.
2.  **Creation**: Allocation of a sandboxed worktree path `{base}/{owner}/{repo}/{job_id}`.
3.  **Mutation**: Worker agents implement changes within the isolated branch and worktree.
4.  **Submission**: Branch pushing and PR creation with mandatory "Never-Merge" markers.
5.  **Babysitting**: Continuous monitoring of CI status and review thread resolution.

Sources: [python/src/worktrees\_hives/issue\_to\_pr.py:10-17](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py), [AGENTS.md:162-172](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [REVIEW.md:7-12](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

### Process Flow Diagram
The following diagram illustrates the sequence from an initial issue to a merge-ready PR status.

```mermaid
flowchart TD
    Start[Issue Identified] --> Discover[Discovery & Partition]
    Discover --> Claim[Claim & Worktree Create]
    Claim --> Worker[Worker Agent Edits]
    Worker --> Push[Git Push --force-with-lease]
    Push --> PRCreate[gh pr create]
    PRCreate --> Babysit[Babysit Cycle]
    Babysit --> CI{CI & Review?}
    CI -- Failed/Blocked --> Fix[Apply Code Fix]
    Fix --> Babysit
    CI -- Green/Approved --> Ready[Merge Ready Report]
    Ready --> Human[Human Merge Decision]
```
Sources: [python/src/worktrees\_hives/issue\_to\_pr.py:126-146](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py), [REVIEW.md:7-12](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

## Safety Invariants and Enforcement

The pipeline implements multiple layers of enforcement to prevent destructive operations or unauthorized repository access.

### Core Safety Rules
*   **Never Merge**: The system is programmatically blocked from invoking `gh pr merge`, merge APIs, or `git merge`.
*   **Force-Push Restrictions**: Only `--force-with-lease` is permitted; bare `--force` and `-f` are rejected at the Rust binary boundary.
*   **Sandboxing**: All work is restricted to a job-specific worktree. Paths are validated to prevent traversal (e.g., `..` escapes).
*   **Fix Budget**: A maximum of three code-fix commits are allowed per PR per babysit cycle to prevent infinite loops.

Sources: [AGENTS.md:16-47](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/git\_safe.rs:59-105](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [python/src/worktrees\_hives/babysit.py:27-28](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

### Comparison of Enforcement Layers
| Layer | Responsibility | Enforcement Type |
| :--- | :--- | :--- |
| **Rust Core** | Path sandboxing, git/gh allowlisting, branch verification | Hard enforcement (Binary boundary) |
| **Python Orchestrator** | Fix budgets, stack ordering, discovery allowlists | Policy enforcement |
| **Agent Skill** | Prompt templates, worker guidance | Soft guidance |

Sources: [AGENTS.md:75-88](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:27-38](https://github.com/rmems/worktree-hive/blob/main/README.md)

## Implementation Details

### IssueToPr Orchestrator
The `IssueToPr` class in Python drives the transition from issue to PR. It uses a `WhClient` to communicate with the Rust core for worktree creation and `subprocess` for validated `git` and `gh` calls.

```python
# python/src/worktrees_hives/issue_to_pr.py:126-146
def run(self) -> IssueToPrResult:
    branch_name = self._branch_name()
    worktree_path = self._worktree_path()

    self._create_worktree(branch_name, worktree_path)
    self._push_branch(branch_name, worktree_path)
    pr_number, pr_url = self._open_pr(branch_name)

    return IssueToPrResult(
        branch_name=branch_name,
        worktree_path=worktree_path,
        pr_number=pr_number,
        pr_url=pr_url,
    )
```
Sources: [python/src/worktrees\_hives/issue\_to\_pr.py:126-146](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

### Git and GH Safety Logic
The Rust `git_safe.rs` module validates every command before execution. It maintains an `ALLOWED_GIT_SUBCOMMANDS` list and specifically checks for forbidden flags.

```rust
// crates/wh-core/src/git_safe.rs:67-73
if is_merge_subcommand(subcommand) {
    return Err(Error::PolicyViolation {
        code: PolicyCode::MergeBlocked,
        message: format!("merge is not allowed: `git {}`", args.join(" ")),
    });
}
```
Sources: [crates/wh-core/src/git\_safe.rs:67-73](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [crates/wh-core/src/git\_safe.rs:18-49](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

## Babysitting and CI Monitoring

Once a PR is opened, the `BabysitCycle` monitors the health of the PR. It classifies the PR state based on GitHub's `mergeStateStatus` and `statusCheckRollup`.

### PR Health Classification
| State | Condition |
| :--- | :--- |
| **HEALTHY** | No conflicts, all CI checks successful, no unresolved threads. |
| **CI_FAILED** | One or more mandatory check runs have failed or timed out. |
| **PENDING_CI** | Required checks are still in progress or queued. |
| **CONFLICTING** | `mergeable` status is `CONFLICTING` or `mergeStateStatus` is `DIRTY`. |
| **UNRESOLVED_THREADS** | Review comments exist that have not been marked as resolved. |

Sources: [python/src/worktrees\_hives/babysit.py:73-90](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [python/src/worktrees\_hives/babysit.py:355-415](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

### Review Thread Handling
The pipeline identifies "actionable" review threads by scanning for keywords like "fix", "update", or "bug". If the fix budget is not exhausted, it triggers a `fix_handler` to apply changes.
Sources: [python/src/worktrees\_hives/babysit.py:539-563](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [python/src/worktrees\_hives/babysit.py:565-585](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Conclusion
The Issue to Pull Request Pipeline provides a robust framework for automated code contributions while maintaining strict safety controls. By segregating high-level orchestration in Python from low-level security enforcement in Rust, the pipeline ensures that agent activity remains isolated, traceable, and incapable of performing unapproved merges or destructive git operations.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
