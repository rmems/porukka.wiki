<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-config mirrored_by=Grok Build: Grok 4.5 (high) -->

# Allowlist & Configuration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [python/src/worktrees_hives/discover.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/discover.py)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [SKILL.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
- [python/src/worktrees_hives/issue_to_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)
- [python/tests/test_watchlist.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_watchlist.py)
- [crates/wh-core/src/git_safe.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/git_safe.rs)

</details>

# Allowlist & Configuration

The **Allowlist & Configuration** system in `worktrees-hives` serves as the primary security boundary and operational framework for controlling repository access and agent behavior. It ensures that automated agents operate only within authorized scopes and adhere to strict safety invariants, such as never-merge policies and constrained force-pushing.

The system is implemented as a hybrid architecture where Python handles high-level orchestration policy and discovery, while the Rust core (`wh-core`) provides hard enforcement of safety-sensitive mutations. Repository access is governed by a deny-by-default owner allowlist, which prevents discovery or scheduling of work for unauthorized organizations.

Sources: [README.md:16-36](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:121-138](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Repository Access Control (Owner Allowlist)

Access to GitHub repositories is controlled via a configured owner allowlist. This is a critical security measure to prevent agents from interacting with unauthorized organizations or repositories.

### Configuration Mechanisms
The allowlist is populated through two primary methods:
1.  **Environment Variable:** The `WH_ALLOWED_OWNERS` variable accepts a comma-separated list of authorized GitHub owners (e.g., `acme,example-org`).
2.  **Explicit API Arguments:** Python APIs accept `owners` or `allowed_owners` arguments to define scope programmatically.

An empty allowlist results in a **deny-by-default** state for multi-owner discovery and scheduling.

Sources: [README.md:92-100](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:17-20](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/discover.py:30-45](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/discover.py)

### Discovery Flow
The discovery module uses the allowlist to filter eligible work before any jobs are partitioned or scheduled.

```mermaid
flowchart TD
    Start[Start Discovery] --> EnvCheck{Check WH_ALLOWED_OWNERS}
    EnvCheck -- Set --> LoadEnv[Load Owners from Env]
    EnvCheck -- Not Set --> ArgCheck{Explicit Owners Provided?}
    LoadEnv --> Combined[Consolidate Owner List]
    ArgCheck -- Yes --> Combined
    ArgCheck -- No --> Deny[Deny Discovery / Return Empty]
    Combined --> Scan[Scan for Repos/Issues]
    Scan --> Filter[Filter by Owner Policy]
    Filter --> Output[Authorized Job List]
```
Sources: [python/src/worktrees_hives/discover.py:183-228](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/discover.py), [python/tests/test_watchlist.py:270-320](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_watchlist.py)

## Hard Safety Invariants

Certain operational rules are non-negotiable and enforced at the Rust core level (`wh-core`) to prevent bypass by malformed prompts or Python-level bugs.

### The Never-Merge Policy
Agents are strictly prohibited from merging pull requests. This is enforced by blocking specific commands and API endpoints:
-   **Blocked CLI Commands:** `gh pr merge`, `gh pr merge --auto`, `git merge`.
-   **Blocked API Endpoints:** REST `PUT /repos/.../merge` and GraphQL `mergePullRequest`.

Sources: [AGENTS.md:14-38](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:16-29](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [crates/wh-core/src/git_safe.rs:77-85](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

### Git Mutation Restrictions
| Category | Permitted | Forbidden |
| :--- | :--- | :--- |
| **Pushing** | `git push --force-with-lease` (Self-branch only) | `git push --force`, `git push -f` |
| **Pulling** | `git pull --rebase`, `git pull --ff-only` | Standard `git pull` (merge-style) |
| **History** | Rebasing feature branches | Any automated merge commits |

Sources: [AGENTS.md:40-52](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:31-44](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [crates/wh-core/src/git_safe.rs:114-165](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

## Operational Configuration

The system uses specific environment variables to define local paths and binary locations.

### Runtime Paths
| Purpose | Environment Variable | Default Path |
| :--- | :--- | :--- |
| Worktree Root | `WH_WORKTREE_BASE` | `~/.local/share/worktrees-hives/worktrees` |
| State/Watched File | `WH_STATE_PATH` | `~/.local/share/worktrees-hives/watched.json` |
| Watchlist (Python) | `WH_WATCHLIST_PATH` | `~/.local/share/worktrees-hives/watchlist.json` |
| Rust Binary | `WH_BIN` | `wh` (from PATH) |

Sources: [AGENTS.md:173-180](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/tests/test_watchlist.py:65-85](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_watchlist.py)

### Agent Fix Budget
The Python orchestrator enforces a "Fix-cap" to prevent runaway automated commit cycles:
-   **Limit:** Maximum of **3 code-fix commits** per PR per babysit cycle.
-   **Exceptions:** Merge commits from rebasing and PR review replies do not count towards this cap.
-   **Cap Hit Behavior:** Agent must stop committing and report residual issues as PR comments.

Sources: [AGENTS.md:54-65](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:46-56](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [python/src/worktrees_hives/issue_to_pr.py:220-245](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

## Validation Logic

The project employs strict validation for all configuration inputs and command arguments to prevent injection and path traversal.

```mermaid
classDiagram
    class IssueToPrConfig {
        +String owner
        +String repo
        +int issue_number
        +String base_branch
        +String remote
        +String repo_path
        +bool auto_link
        +validate()
    }
    class PathValidator {
        +reject_traversal(segment)
        +reject_option_injection(value)
    }
    IssueToPrConfig ..> PathValidator : uses
```
Sources: [python/src/worktrees_hives/issue_to_pr.py:65-95](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py), [python/tests/test_watchlist.py:100-125](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_watchlist.py)

### Segment Validation Rules
-   **Remotes/Branches:** Must match `^[A-Za-z0-9][A-Za-z0-9._\-]*$` and cannot start with `-` (option injection protection).
-   **Path Segments:** Owners and repos cannot be `.` or `..` and must not contain separators like `/`, `\`, or `:`.

Sources: [python/src/worktrees_hives/issue_to_pr.py:44-55](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py), [python/src/worktrees_hives/issue_to_pr.py:465-495](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

## Summary
The **Allowlist & Configuration** module provides a defense-in-depth security model. By combining soft Python-level orchestration policies (like the fix budget) with hard Rust-level enforcement (like the never-merge and force-push blocks), `worktrees-hives` ensures that automated agents remain safe, predictable, and restricted to operator-approved repository scopes.

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
