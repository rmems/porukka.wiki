<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-hybrid-arch mirrored_by=Grok Build: Grok 4.5 (high) -->

# Python/Rust Hybrid Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
- [SKILL.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
- [crates/wh-core/src/git_safe.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/git_safe.rs)
- [python/src/worktrees_hives/issue_to_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)
- [crates/wh/src/main.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh/src/main.rs)

</details>

# Python/Rust Hybrid Architecture

The `worktrees-hives` project utilizes a Python/Rust hybrid architecture designed to balance rapid iteration with strict safety enforcement. In this system, Rust serves as the "Safety Core," owning performance, memory discipline, and hard enforcement of safety policies regarding version control mutations. Python acts as the "Orchestrator," handling high-level policies, agent coordination, human-readable reporting, and ecosystem integration.

This hybrid approach ensures that safety-critical operations—such as preventing automated PR merges or prohibiting destructive force-pushes—are enforced at the binary boundary. This prevents malformed agent prompts or Python-level bugs from bypassing established safety invariants. The communication between these layers is handled via a CLI-first interface using versioned JSON envelopes rather than in-process ABIs like PyO3.

Sources: [README.md:12-25](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:144-158](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [REVIEW.md:53-56](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

## Architectural Layers

The architecture is divided into four distinct layers, each with specific responsibilities and ownership boundaries.

| Layer | Component | Primary Responsibilities |
| :--- | :--- | :--- |
| **Agent Skill** | `SKILL.md` | Prompts and guidance for when/how agents invoke tooling. |
| **Orchestrator** | `worktrees_hives` (Python) | Discovery, partitioning, issue-to-PR policy, babysit loops, and reporting. |
| **Safety Core** | `wh-core` / `wh` (Rust) | Worktree management, process supervision, path sandboxing, and hard safety stops. |
| **External** | `git` / `gh` / OS | Version control primitives and OS-level process management. |

Sources: [README.md:27-38](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:160-169](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### Component Relationship Flow

The following diagram illustrates the flow of intent from the agent platform through the hybrid layers to the underlying operating system tools.

```mermaid
flowchart TD
    subgraph Layer_1 [Agent Platform]
        A[Agent Skill / SKILL.md]
    end

    subgraph Layer_2 [Python Orchestrator]
        B[worktrees_hives package]
    end

    subgraph Layer_3 [Rust Safety Core]
        C[wh CLI / wh-core]
    end

    subgraph Layer_4 [System Tools]
        D[git / gh / OS]
    end

    A -- "Intent & Context" --> B
    B -- "wh CLI + JSON v1" --> C
    C -- "Validated Subprocesses" --> D
```

This flow ensures that the Python layer can only interact with the filesystem and git via the Rust binary, which applies hard safety checks.
Sources: [README.md:17-25](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:150-158](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## The Python/Rust Boundary

The interface between Python and Rust is a versioned JSON contract. The Python orchestrator invokes the Rust `wh` binary as a subprocess, passing commands and receiving structured responses.

### JSON Envelope V1
Standard output from the Rust CLI is machine-readable JSON when the `--json` flag is provided. Diagnostic information is sent to standard error. The envelope follows this structure:

```json
{
  "ok": true,
  "schema_version": 1,
  "command": "worktree.create",
  "data": {
    "path": "/absolute/path",
    "branch": "feature/branch"
  },
  "error": null
}
```
Sources: [AGENTS.md:204-213](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [crates/wh/src/main.rs:136-160](https://github.com/rmems/worktree-hive/blob/main/crates/wh/src/main.rs)

### Communication Flow
When the Python layer requires a mutation (e.g., creating a worktree), it follows a specific sequence of validation and execution:

```mermaid
sequenceDiagram
    participant P as Python Orchestrator
    participant R as Rust CLI (wh)
    participant S as Safety Core (wh-core)
    participant G as Git Subprocess

    P->>R: wh worktree create --json ...
    R->>S: Validate args & Sandbox
    S->>S: Verify Branch Status
    alt Safety Check Passes
        S->>G: git worktree add ...
        G-->>S: Success
        S-->>R: Worktree Metadata
        R-->>P: JSON Success Response
    else Safety Violation
        S-->>R: PolicyViolation Error
        R-->>P: JSON Error (Exit Code 2)
    end
```

Sources: [crates/wh-core/src/git_safe.rs:170-192](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [python/src/worktrees_hives/issue_to_pr.py:210-225](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

## Hard Safety Enforcement (Rust)

Rust owns the "hard" safety boundary. While Python may implement high-level logic (like a commit budget), the Rust core is responsible for rejecting unsafe operations at the process boundary.

### Safety Invariants
*   **Never Merge:** Commands like `gh pr merge` or merge-related API calls are strictly blocked in `wh-core`.
*   **Force-Push Restrictions:** Bare `--force` or `-f` flags are rejected. Only `--force-with-lease` is permitted for rebasing.
*   **Path Sandboxing:** Mutating operations must remain within the configured worktree base (defaulting to `~/.local/share/worktrees-hives/worktrees`).
*   **Branch Verification:** Mutating commands verify that the current branch matches the assigned job branch before execution.

Sources: [README.0.md:46-56](https://github.com/rmems/worktree-hive/blob/main/README.0.md), [crates/wh-core/src/git_safe.rs:9-15](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [crates/wh-core/src/worktree.rs:188-198](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/worktree.rs)

### Validated Command Implementation
The `SafeGitCommand` and `SafeGhCommand` structures in Rust validate arguments against allowlists and denylists before spawning any subprocess.

```rust
// crates/wh-core/src/git_safe.rs:88-100
if is_merge_subcommand(subcommand) {
    return Err(Error::PolicyViolation {
        code: PolicyCode::MergeBlocked,
        message: format!("merge is not allowed: `git {}`", args.join(" ")),
    });
}

if args.iter().any(|a| is_bare_force_flag(a)) {
    return Err(Error::PolicyViolation {
        code: PolicyCode::BareForcePush,
        message: "bare --force/-f is not allowed; use --force-with-lease only".to_owned(),
    });
}
```
Sources: [crates/wh-core/src/git_safe.rs:88-105](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs)

## Orchestration Logic (Python)

Python manages the high-level workflow, coordinating multiple agents and reporting status to humans. It implements "soft" policies that are not security boundaries but facilitate the agentic workflow.

### Key Responsibilities
*   **Discovery & Partitioning:** Identifying work in GitHub/Linear and assigning it to isolated jobs.
*   **Fix Budgets:** Enforcing a limit of **3 code-fix commits per PR** per babysit cycle.
*   **Attribution:** Ensuring every PR comment and commit message includes agent identification and commit SHAs.
*   **Stack Management:** Processing stacked pull requests from the bottom of the stack upward.

Sources: [README.md:29-33](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:32-41](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/issue_to_pr.py:1-17](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

### Subprocess Bridge
The `WhClient` in Python abstracts the interaction with the `wh` binary, locating it via the `WH_BIN` environment variable or the system `PATH`.

```python
# python/src/worktrees_hives/issue_to_pr.py:206-225
try:
    resp = self._wh.run(
        "worktree",
        "create",
        "--repo",
        self._cfg.repo_path,
        self._cfg.owner,
        self._cfg.repo,
        job_id,
        branch_name,
    )
except WhError as exc:
    self._step = Step.FAILED
    raise IssueToPrError(Step.INIT, str(exc)) from exc
```
Sources: [python/src/worktrees_hives/issue_to_pr.py:206-225](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py), [REVIEW.md:82-89](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

## Summary

The Python/Rust Hybrid Architecture provides a robust framework for agentic automation by separating policy from enforcement. Python’s flexibility allows for complex orchestration of subagents and CI monitoring, while Rust’s safety-centric design prevents automated agents from performing destructive or unauthorized actions on sensitive repositories. This "Defense in Depth" strategy ensures that even if an agent's logic fails, the underlying system remains secure.

Sources: [README.md:40-44](https://github.com/rmems/worktree-hive/blob/main/README.md), [SKILL.md:65-71](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
