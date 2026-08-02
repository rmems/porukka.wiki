<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-prompt-templates mirrored_by=Grok Build: Grok 4.5 (high) -->

# Safe Subagent Prompts

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [SKILL.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [python/src/worktrees_hives/issue_to_pr.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/issue_to_pr.py)
- [crates/wh-core/src/git_safe.rs](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/crates/wh-core/src/git_safe.rs)
</details>

# Safe Subagent Prompts

Safe Subagent Prompts constitute the primary interface and instruction set for AI coding agents participating in the `worktrees-hives` ecosystem. These prompts are designed to ensure that agents operate within strict safety boundaries, preventing automated merges and destructive repository operations while performing tasks like issue discovery, code changes, and pull request (PR) babysitting. Sources: [SKILL.md:1-12](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [README.md:1-10](https://github.com/rmems/worktree-hive/blob/main/README.md)

The scope of these prompts covers the entire lifecycle of a subagent job, from initial worktree isolation to final status reporting. While the prompts provide portable guidance across different agent platforms, they are backed by multi-layered enforcement in Python and Rust to ensure non-negotiable safety invariants are maintained. Sources: [AGENTS.md:12-20](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:94-106](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## Safety Guardrails and Prohibitions

The core of safe subagent prompting is a set of absolute prohibitions that no agent, orchestrator, or platform may relax. These rules are explicitly defined to prevent unauthorized modifications to the repository's history or state. Sources: [AGENTS.md:12-25](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:14-16](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

### Deny-list (Never Execute)

Agents are strictly forbidden from executing commands that perform merges or destructive pushes.

| Command / Operation | Reason |
| :--- | :--- |
| `gh pr merge` | Agents never merge PRs. A human must merge. |
| `gh pr merge --auto` | Auto-merge is still a merge. |
| `git push --force` (bare) | Destructive; loses history. |
| `git push -f` (bare) | Short form of same destructive push. |
| GraphQL `mergePullRequest` | Merge via API is still a merge. |
| REST `PUT /repos/.../merge` | Merge via REST is still a merge. |

Sources: [SKILL.md:18-27](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [AGENTS.md:32-40](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### Multi-Layered Enforcement

The safety of subagent prompts is not purely reliant on the agent's adherence to instructions. The architecture implements defense-in-depth across three layers:

1.  **Agent Skill (`SKILL.md`):** Portable prompt templates providing soft guidance.
2.  **Python Orchestrator:** Validates paths, counts fix commits, and blocks deny-listed commands in the subprocess bridge.
3.  **Rust Core (`wh-core`):** Hard enforcement layer that rejects unsafe git/GitHub operations at the process boundary.

Sources: [AGENTS.md:94-106](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:94-106](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

```mermaid
flowchart TD
    A[Agent Intent] --> B[Skill Prompt Guidance]
    B --> C[Python Orchestrator Validation]
    C --> D[Rust Core Hard Enforcement]
    D --> E{Git / GH Safe Execution}
    E -- Success --> F[Return JSON Result]
    E -- Violation --> G[Exit Code 2 / Policy Error]
```
This diagram illustrates how an agent's intent is filtered through multiple safety layers before reaching the actual system tools. Sources: [AGENTS.md:108-125](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:21-35](https://github.com/rmems/worktree-hive/blob/main/README.md)

## Operational Guidelines for Subagents

### Fix-Cap Semantics
To prevent runaway loops or excessive automated noise, each PR is limited to a maximum of **3 code-fix commits** per babysit cycle.
*   **Included:** Commits changing source code, tests, configuration, or behavior-affecting docs.
*   **Excluded:** Merge commits from rebasing, CI-triggered commits, and reply comments.
*   **Cap Action:** Upon reaching the cap, the agent must stop committing and report residual issues via PR comments.

Sources: [SKILL.md:39-48](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [AGENTS.md:46-56](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### Pre-Edit Checklist
Before any code modification, subagent prompts must require the agent to verify its environment:
*   **Worktree Isolation:** Confirming `pwd` is inside `{worktree_root}/{owner}/{repo}/{job_id}`.
*   **Branch Correctness:** Ensuring `git branch --show-current` matches the assigned feature branch.
*   **Clean State:** Verifying no uncommitted changes exist.
*   **No Cross-Boundary Edits:** Ensuring no absolute paths or `../` paths outside the worktree root are used.

Sources: [SKILL.md:52-64](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [AGENTS.md:58-70](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Subagent Communication and Reporting

When spawning a worker subagent, specific prompt templates are used to ensure the agent reports its status accurately. Every PR comment and commit message generated by an agent must include **Agent Attribution**. Sources: [AGENTS.md:72-78](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [SKILL.md:80-92](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

### Final Status Reporting
At the end of a cycle, the agent's prompt directs it to report:
*   **PR Status:** Open, Ready for review, or Blocked.
*   **Fix Count:** Expressed as a fraction (e.g., "2/3").
*   **Residual Issues:** Unresolved CI failures or review threads.
*   **Commit SHA:** The SHA of the pushed fix in any reply.

Sources: [SKILL.md:68-78](https://github.com/rmems/worktree-hive/blob/main/SKILL.md), [AGENTS.md:72-80](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### Worker Prompt Template
A standard platform-neutral template is provided for subagent initialization:
```text
SAFETY RULES (non-negotiable):
- NEVER merge a PR or invoke any merge API/CLI
- NEVER use bare `git push --force` or `git push -f`
- `git push --force-with-lease` is allowed only for rebasing your own branch
- NEVER edit files outside your assigned worktree
- NEVER commit more than 3 code-fix commits per babysit cycle
- Before editing, verify: worktree path, branch name, clean state
- After pushing, reply with SHA and agent attribution
- When at cap, report residual issues; do not push more code
```
Sources: [SKILL.md:82-92](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## Safe Command Execution Flow

The system uses a specific sequence to ensure that even "allowed" mutations like `git push --force-with-lease` are safe.

```mermaid
sequenceDiagram
    participant Agent as Worker Subagent
    participant Python as Python Bridge
    participant Rust as wh-core
    participant Git as Git Subprocess

    Agent->>Python: Request push --force-with-lease
    Python->>Rust: Invoke wh git-safe --expected-branch <br/>[branch] push ...
    Rust->>Rust: Verify current branch matches expected
    Rust->>Rust: Verify no bare --force flags
    Rust->>Git: git push --force-with-lease
    Git-->>Rust: Exit Status
    Rust-->>Python: JSON Response {ok: true, exit_code: X}
    Python-->>Agent: Result
```
This diagram demonstrates the validation chain for a mutating git command. Sources: [crates/wh-core/src/git_safe.rs:200-240](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [python/src/worktrees_hives/issue_to_pr.py:195-230](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

### Internal Validation Logic
The `SafeGitCommand` and `SafeGhCommand` structures in Rust provide the final validation of these prompt-driven intents. For example, `SafeGitCommand` rejects `git merge` subcommands and any `git push` variants that involve `--mirror`, `--delete`, or `--all`, as these could affect repository state outside the agent's assigned scope. Sources: [crates/wh-core/src/git_safe.rs:114-160](https://github.com/rmems/worktree-hive/blob/main/crates/wh-core/src/git_safe.rs), [python/src/worktrees_hives/issue_to_pr.py:155-180](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/issue_to_pr.py)

## Summary
Safe Subagent Prompts are the foundational instructions that govern AI interactions with the `worktrees-hives` system. By combining explicit rules in `SKILL.md` with hard enforcement in `wh-core`, the system ensures that subagents remain isolated within their worktrees, respect a strict commit budget, and never perform automated merges, maintaining human control over the repository's final state. Sources: [README.md:46-60](https://github.com/rmems/worktree-hive/blob/main/README.md), [AGENTS.md:12-25](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
