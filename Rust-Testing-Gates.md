<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-rust-testing mirrored_by=Grok Build: Grok 4.5 (high) -->

# Rust Testing Gates

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [crates/wh-core/src/git_safe.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/git_safe.rs)
- [crates/wh-core/src/worktree.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/worktree.rs)
- [crates/wh-core/src/supervisor.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/supervisor.rs)
- [SKILL.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
</details>

# Rust Testing Gates

Rust Testing Gates in the `worktrees-hives` project represent the primary safety and quality enforcement layer. Unlike "soft" policy constraints in the Python orchestrator or agent prompts, the Rust core (`wh-core`) implements "hard" enforcement gates that reject unsafe `git` or `gh` operations at the process boundary. These gates ensure that no malformed prompt or orchestrator bug can bypass critical safety invariants, such as the prohibition against automated merges and destructive force-pushes.

The testing gates function at two distinct levels: 
1. **Runtime Safety Gates:** Real-time validation of commands executed by agents, including subcommand allowlisting, branch verification, and path sandboxing.
2. **Contributor Quality Gates:** Static and dynamic checks (formatting, linting, and unit testing) required for code to be considered merge-ready.

Sources: [README.md:12-25](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:112-126](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:86-94](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## Runtime Safety Gates

The core architecture of `wh-core` revolves around `SafeGitCommand` and `SafeGhCommand`, which act as gatekeepers for all subprocess execution.

### Command Allowlisting
Every `git` and `gh` command is validated against a strict allowlist. If a subcommand is not explicitly listed, the gate rejects the operation with a `PolicyViolation` error.

| Tool | Allowed Subcommands (Examples) | Blocked/Excluded |
| :--- | :--- | :--- |
| **Git** | `add`, `commit`, `push`, `pull`, `rebase`, `rev-parse`, `status` | `merge`, `mergetool`, `gc` |
| **GH CLI** | `auth`, `issue`, `pr` (limited), `repo`, `workflow` | `api`, `pr merge`, `pr ready` |

Sources: [crates/wh-core/src/git_safe.rs:13-73](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [REVIEW.md:58-62](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

### The "Never-Merge" Gate
The most critical gate is the absolute prohibition of automated merges. The system monitors command structures to prevent merge operations, even when attempted through the GitHub CLI.

*   **Git Level:** Subcommands `merge` and `mergetool` are blocked.
*   **GH Level:** `gh pr merge` and `gh pr update-branch` (which creates merge commits) are blocked.
*   **API Level:** `gh api` is entirely excluded from the allowlist to prevent bypassing gates via REST or GraphQL merge endpoints.

Sources: [crates/wh-core/src/git_safe.rs:75-88](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [AGENTS.md:14-25](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:18-28](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

### Force-Push Restrictions
The system implements a gate that strictly forbids bare `--force` or `-f` flags. Only `--force-with-lease` is permitted, and only under specific conditions (e.g., rebasing the agent's own assigned branch). The gate also scans for:
*   Combined short clusters (e.g., `git push -fu`).
*   Force-push refspecs prefixed with `+` (e.g., `git push origin +main`).
*   The `--mirror` flag, which can perform destructive updates.

Sources: [crates/wh-core/src/git_safe.rs:118-144](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [REVIEW.md:31-32](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

## Logic Flow of Runtime Gates

The following diagram illustrates the sequence of validation checks performed by the Rust core before any mutating command is executed.

```mermaid
flowchart TD
    Start[Command Received] --> ValidSub[Check Subcommand Allowlist]
    ValidSub -- Rejected --> Error[PolicyViolation Error]
    ValidSub -- Allowed --> MergeCheck{Is Merge?}
    MergeCheck -- Yes --> Error
    MergeCheck -- No --> ForceCheck{Bare Force?}
    ForceCheck -- Yes --> Error
    ForceCheck -- No --> Mutate{Is Mutating?}
    Mutate -- No --> Exec[Execute Subprocess]
    Mutate -- Yes --> BranchVerify[Verify Current Branch matches Expected]
    BranchVerify -- Mismatch --> Error
    BranchVerify -- Match --> Sandbox[Check Path Sandbox]
    Sandbox -- Escape Detected --> Error
    Sandbox -- Safe --> Exec
```
The logic ensures that branch verification occurs immediately before mutation to minimize Time-of-Check to Time-of-Use (TOCTOU) risks. 
Sources: [crates/wh-core/src/git_safe.rs:95-197](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [REVIEW.md:63-65](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

## Path and Sandbox Gates

The `WorktreeManager` in `wh-core` enforces path-based gates to ensure agent activity is confined to assigned directories.

### Sandbox Invariants
1. **Worktree Isolation:** All worktrees must reside under the `WH_WORKTREE_BASE`.
2. **Symlink Rejection:** The system explicitly rejects symlink components within the owner/repo/job segments to prevent directory traversal attacks that could escape the sandbox.
3. **Canonicalization:** Paths are canonicalized to handle OS aliases (like macOS `/var` vs `/private/var`) before performing starts-with comparisons.

Sources: [crates/wh-core/src/worktree.rs:43-54](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs), [crates/wh-core/src/worktree.rs:343-376](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs), [REVIEW.md:33-35](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

### Worktree Logic Verification
When creating a worktree, the logic ensures the branch is created from a specific start point to prevent leaking unrelated commits.

```mermaid
sequenceDiagram
    participant P as Python Orchestrator
    participant R as Rust wh-core
    participant G as Git Subprocess
    P->>R: worktree create (owner, repo, job_id, branch)
    R->>R: Verify Path Sandbox
    R->>G: rev-parse --is-bare-repository
    R->>G: show-ref --verify refs/heads/branch
    alt Branch Missing
        R->>G: branch [branch]
    end
    R->>G: worktree add -- [path] [branch]
    G-->>R: Success/Failure
    alt Failure
        R->>G: branch -D [branch] (Rollback)
    end
    R-->>P: SuccessResponse (JSON)
```
Sources: [crates/wh-core/src/worktree.rs:72-135](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs)

## Contributor Quality Gates

In addition to runtime security, the project defines standard testing gates for developers contributing to the codebase. These are documented in `README.md` and `REVIEW.md`.

### Mandatory Verification Suite
Every pull request must pass the following Rust-specific testing gates:
*   **Format Gate:** `cargo fmt --all -- --check` ensures consistent code style.
*   **Lint Gate:** `cargo clippy --workspace --all-targets -- -D warnings` enforces idiomatic code and prevents common pitfalls.
*   **Test Gate:** `cargo test --workspace` executes unit and integration tests.

### Safety Lints
The project workspace enforces a strict `unsafe_code = "deny"` policy at the compiler level. Unsafe Rust is forbidden unless a specifically reviewed design justifies its use.

Sources: [README.md:95-103](https://github.com/rmems/worktree-hive/blob/main/README.md), [REVIEW.md:69-75](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md), [Cargo.toml:19-21](https://github.com/rmems/worktree-hive/blob/main/Cargo.toml)

## Conclusion

Rust Testing Gates serve as the authoritative safety layer for `worktrees-hives`. By moving safety enforcement from soft prompt guidance to hard-coded Rust primitives, the system ensures that critical operations—like branch mutation and PR management—always occur within a validated sandbox. These gates, combined with the contributor quality suite, maintain the project's integrity in a multi-agent environment.

Sources: [AGENTS.md:123-126](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:27-33](https://github.com/rmems/worktree-hive/blob/main/README.md)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
