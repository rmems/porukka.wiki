<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-discovery mirrored_by=Grok Build: Grok 4.5 (high) -->

# Job Discovery & Partitioning

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [python/src/worktrees_hives/discover.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/discover.py)
- [python/src/worktrees_hives/claim.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/claim.py)
- [python/src/worktrees_hives/issue_to_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)
- [python/src/worktrees_hives/bridge.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/bridge.py)
- [crates/wh-core/src/worktree.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/worktree.rs)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
</details>

# Job Discovery & Partitioning

Job Discovery & Partitioning is the process within `worktrees-hives` where potential work (GitHub issues or Pull Requests) is identified and allocated into isolated execution environments. This system ensures that coding agents operate within a controlled scope, adhering to an owner allowlist and safe repository boundaries. The Python orchestrator handles the high-level discovery and partitioning policy, while the Rust core enforces hard safety during the subsequent allocation of resources.

The process begins by scanning configured repository owners for open issues or PRs, filtering them based on criteria such as labels or milestones, and then "claiming" them. A claim involves deriving a unique job ID and creating a sandboxed git worktree, which prevents agents from interfering with one another or the main repository state.

Sources: [AGENTS.md:144-165](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/discover.py:1-20](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/discover.py), [python/src/worktrees_hives/claim.py:1-18](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/claim.py)

## Discovery Mechanism

The discovery system leverages the GitHub CLI (`gh`) to scan for work. It is designed to be "fail-closed," meaning it will not perform multi-owner discovery unless a specific owner allowlist is configured via the `WH_ALLOWED_OWNERS` environment variable or explicit API arguments.

### Discovery Workflow
The following diagram illustrates the flow from initial configuration to the generation of a discovery result.

```mermaid
flowchart TD
    Start[Start Discovery] --> Auth{Check GH Auth}
    Auth -->|Fail| AuthError[Return Auth Error]
    Auth -->|Success| LoadOwners[Load Allowed Owners]
    LoadOwners --> Iterate[Iterate Owners]
    Iterate --> ListRepos[List Repos for Owner]
    ListRepos --> GetItems[Fetch Issues & PRs]
    GetItems --> Filter[Apply Filters]
    Filter --> Format[Format Discovery Result]
    Format --> End[Return Result to Orchestrator]
```
Sources: [python/src/worktrees_hives/discover.py:189-220](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/discover.py), [AGENTS.md:20-25](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### Key Discovery Data Structures

| Structure | Purpose | Description |
| :--- | :--- | :--- |
| `Issue` | Data Model | Represents a GitHub issue or PR with fields like number, title, state, and labels. |
| `DiscoveryResult` | Result Container | Aggregates all found issues, errors encountered, and owners scanned. |
| `IssueState` | Enum | Defines discovery scope: `OPEN` or `CLOSED`. |

Sources: [python/src/worktrees_hives/discover.py:46-95](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/discover.py)

## Job Partitioning and Claims

Once work is discovered, it must be partitioned into a "Claim." This stage transitions the task from a remote GitHub entity to a local, isolated job. Partitioning is handled by the `ClaimManager`, which ensures that every job has a unique identity and a dedicated filesystem path.

### The Claim Process
The claim process enforces repository scope and prevents path traversal attacks by validating every segment of the job's identity.

```mermaid
sequenceDiagram
    participant P as Python Orchestrator
    participant CM as ClaimManager
    participant R as Rust Core (wh)
    participant FS as Filesystem
    
    P->>CM: claim_issue(owner, repo, issue)
    CM->>CM: Validate Allowlist
    CM->>CM: Derive Path & Job ID
    CM->>CM: Assert Path Not Exists
    CM->>R: wh worktree create
    R->>FS: Create Sandboxed Worktree
    R-->>CM: Success(Path, Branch)
    CM->>CM: Verify Isolation Policy
    CM-->>P: Return ClaimResult
```
Sources: [python/src/worktrees_hives/claim.py:108-144](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/claim.py), [crates/wh-core/src/worktree.rs:60-100](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs)

### Security Invariants in Partitioning
1.  **Segment Validation**: The `owner`, `repo`, and `job_id` segments are strictly validated to prevent `..` traversal or option injection (e.g., segments cannot start with `-`).
2.  **Allowlist Enforcement**: Multi-owner discovery and scheduling are denied by default unless the owner is in the `WH_ALLOWED_OWNERS` list.
3.  **Worktree Isolation**: Every job is allocated a path following the pattern: `{base}/{owner}/{repo}/{job_id}`.

Sources: [python/src/worktrees_hives/claim.py:270-295](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/claim.py), [AGENTS.md:20-25](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh-core/src/worktree.rs:136-140](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs)

## Worktree Allocation

The actual creation of the isolated environment is a Rust-owned responsibility performed by the `WorktreeManager` in `wh-core`. This layer enforces hard safety by using `git worktree` commands that are sandboxed.

### Path Resolution
Rust canonicalizes the base path to handle OS-specific aliases (like macOS `/var` vs `/private/var`) and ensures the final worktree path is strictly within the configured sandbox.

```rust
pub fn create(
    &self,
    repo_root: &Path,
    owner: &str,
    repo: &str,
    job_id: &str,
    branch: &str,
) -> Result<Worktree> {
    // Derive path: {base}/{owner}/{repo}/{job_id}
    let base = self.base_path()?;
    let worktree_path = derive_worktree_path(base, owner, repo, job_id)?;

    // Reject symlink components to prevent escape
    reject_symlink_components_under(base, &worktree_path)?;
    
    // git worktree add ...
}
```
Sources: [crates/wh-core/src/worktree.rs:69-105](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs)

### Comparison of Discovery vs. Claiming

| Feature | Discovery (`discover.py`) | Claiming (`claim.py` / `worktree.rs`) |
| :--- | :--- | :--- |
| **Primary Tool** | `gh` (GitHub CLI) | `git worktree` |
| **Logic Layer** | Python (Orchestration Policy) | Rust (Hard Safety Enforcement) |
| **Output** | List of `Issue` objects | `ClaimResult` with path and branch |
| **Safety Check** | Owner Allowlist | Path Sandboxing & Symlink Rejection |

Sources: [AGENTS.md:112-135](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/claim.py:34-40](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/claim.py)

## Implementation Details

### Issue to PR Transition
The `IssueToPr` orchestrator drives the transition from a discovered issue to a PR. It uses the `wh` client to create the worktree and then handles the branch pushing and PR opening via `gh`. A critical safety invariant is that the system **never** auto-merges; it only prepares the PR for a human.

Sources: [python/src/worktrees_hives/issue_to_pr.py:10-25](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

### Failure Handling
If a worktree creation fails (e.g., due to an existing directory or a git error), the Python orchestrator catches these as `ClaimError` or `IsolationError`. The Rust core provides detailed JSON envelopes describing why a command failed, which the Python bridge translates into actionable policy errors.

Sources: [python/src/worktrees_hives/claim.py:53-65](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/claim.py), [python/src/worktrees_hives/bridge.py](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/bridge.py)

## Summary
Job Discovery & Partitioning provides the foundational security and organizational structure for `worktrees-hives`. By combining flexible Python-based discovery policies with rigid Rust-based filesystem and git safety enforcements, the project ensures that agents can be deployed across multiple repositories and owners without the risk of cross-job interference or unauthorized repository access.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
