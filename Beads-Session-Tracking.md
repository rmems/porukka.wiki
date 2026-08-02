<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-beads-tracking mirrored_by=Grok Build: Grok 4.5 (high) -->

# Beads Session Tracking

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CLAUDE.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/CLAUDE.md)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [README.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/README.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
- [python/src/worktrees_hives/babysit.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/babysit.py)
</details>

# Beads Session Tracking

Beads session tracking is a local, decentralized task management and knowledge retention system integrated into the `worktrees-hives` project. It utilizes the `bd` (beads) tool to manage the workflow context for AI agents and human contributors, ensuring that session states, issue claims, and persistent knowledge are maintained across development cycles.

Within the project architecture, Beads serves as the local source of truth for task status, complementing external platforms like GitHub and Linear. It is specifically designed to prevent "stranded work" by enforcing a strict session completion protocol that requires pushing changes to remote repositories before a session is considered closed.

Sources: [CLAUDE.md:7-13](https://github.com/rmems/worktree-hive/blob/main/CLAUDE.md), [AGENTS.md:121-125](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [README.md:38-40](https://github.com/rmems/worktree-hive/blob/main/README.md)

## Architecture and Data Storage

Beads operates using a hybrid storage model that combines the performance of a local database with the visibility of flat files for Git tracking.

*   **Dolt Database:** Active issues and session data live in a local Dolt database, which provides relational capabilities and versioning.
*   **Git Sync:** Synchronization across environments is achieved using `refs/dolt/data` on the Git remote.
*   **Passive Export:** A JSON Lines file located at `.beads/issues.jsonl` serves as a passive export of the issue state, allowing for easy inspection and secondary indexing.
*   **Knowledge Persistence:** The `bd remember` command is used for persistent knowledge, replacing the need for static `MEMORY.md` files.

Sources: [CLAUDE.md:20-22](https://github.com/rmems/worktree-hive/blob/main/CLAUDE.md), [AGENTS.md:131-133](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### Workflow Diagram
The following diagram illustrates how beads integrates into the standard agent workflow:

```mermaid
flowchart TD
    Start([Start Session]) --> Prime[bd prime: Load Context]
    Prime --> Ready[bd ready: Find Work]
    Ready --> Claim[bd update ID --claim]
    Claim --> Work[Perform Technical Task]
    Work --> Close[bd close ID: Complete Task]
    Close --> EndFlow{End Session?}
    EndFlow -- Yes --> Protocol[Session Close Protocol]
    EndFlow -- No --> Ready
    Protocol --> Push[git push: Mandatory]
    Push --> Finish([Session Closed])
```
Sources: [CLAUDE.md:10-18](https://github.com/rmems/worktree-hive/blob/main/CLAUDE.md), [CLAUDE.md:26-38](https://github.com/rmems/worktree-hive/blob/main/CLAUDE.md)

## Command Reference

The `bd` CLI is the primary interface for managing session tracking. Agents are strictly prohibited from using alternative task tracking methods like `TODO` lists or custom markdown files.

| Command | Description |
| :--- | :--- |
| `bd prime` | View full workflow context and command reference. |
| `bd ready` | Discover available tasks or "beads" that can be claimed. |
| `bd show <id>` | View technical details and context for a specific issue. |
| `bd update <id> --claim` | Claim a specific task for the current session. |
| `bd close <id>` | Mark a claimed task as completed. |
| `bd remember` | Store persistent knowledge or context for future sessions. |

Sources: [CLAUDE.md:10-22](https://github.com/rmems/worktree-hive/blob/main/CLAUDE.md), [AGENTS.md:123-133](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Mandatory Session Completion Protocol

A session is never considered complete until a specific set of cleanup and synchronization steps are performed. This prevents context loss and ensures that the local Dolt-backed state is synchronized with the remote repository.

1.  **Issue Creation:** New issues must be filed for any work remaining or discovered during the session.
2.  **Quality Gates:** Linters, tests, and build checks must be executed if any code was modified.
3.  **Status Update:** Finished work must be closed via `bd close`, and in-progress items must be updated.
4.  **Synchronization:** A `git pull --rebase` followed by a `git push` is mandatory. The `git status` command must confirm the local branch is "up to date with origin."
5.  **Cleanup:** Stashes should be cleared and remote branches pruned.
6.  **Hand-off:** Explicit context must be provided for the next session or agent.

Sources: [CLAUDE.md:24-41](https://github.com/rmems/worktree-hive/blob/main/CLAUDE.md), [AGENTS.md:135-152](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

### Session Close Sequence
This sequence diagram shows the interaction between the user/agent and the system during the mandatory push protocol:

```mermaid
sequenceDiagram
    participant Agent
    participant Beads as bd (Local DB)
    participant Git as Git Client
    participant Remote as Git Remote

    Agent->>Beads: bd close <id>
    Note right of Agent: Quality gates passed
    Agent->>Git: git pull --rebase
    Remote-->>Git: Latest changes
    Git->>Git: Rebase local commits
    Agent->>Git: git push
    Git->>Remote: Sync commits & refs/dolt/data
    Remote-->>Git: Success
    Git-->>Agent: "up to date with origin"
```
Sources: [CLAUDE.md:26-38](https://github.com/rmems/worktree-hive/blob/main/CLAUDE.md), [AGENTS.md:130-133](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

## Safety and Integration

Beads session tracking is an integral part of the `worktrees-hives` safety layer. While the Rust core enforces hard safety (like prohibiting `gh pr merge`), Beads ensures the operational integrity of the session itself.

*   **Traceability:** Every PR created by the `IssueToPr` orchestrator must reflect session work accurately within Beads.
*   **Isolation:** While agents work in isolated worktrees (e.g., `{base}/{owner}/{repo}/{job_id}`), Beads maintains the high-level task state that bridges these isolated environments.
*   **Merge Prohibition:** Beads indicates when a task is "ready," but a human remains responsible for the final merge decision as the orchestrator never auto-merges.

Sources: [REVIEW.md:13-16](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md), [REVIEW.md:27-30](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md), [AGENTS.md:107-111](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [python/src/worktrees_hives/babysit.py:27-35](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py)

## Summary

Beads Session Tracking provides the necessary glue for decentralized agent orchestration in `worktrees-hives`. By forcing local Dolt database states to sync via Git remotes and mandating a strict session-end protocol, the system ensures that task context is never lost, even when multiple agents or human contributors move between different isolated worktrees.

Sources: [CLAUDE.md:41](https://github.com/rmems/worktree-hive/blob/main/CLAUDE.md), [AGENTS.md:152](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
