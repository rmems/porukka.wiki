<!-- Cubic wiki source=rmems/worktree-hive pageRef=page-attribution mirrored_by=Grok Build: Grok 4.5 (high) -->

# Agent Attribution Logging

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [python/src/worktrees_hives/attribution.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/attribution.py)
- [python/tests/test_attribution.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/tests/test_attribution.py)
- [AGENTS.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/AGENTS.md)
- [REVIEW.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/REVIEW.md)
- [SKILL.md](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/SKILL.md)
- [python/src/worktrees_hives/babysit.py](https://github.com/rmems/worktree-hive/blob/e0817f74f778a944a9c2affbdcab17df6bc9d0a2/python/src/worktrees_hives/babysit.py)
</details>

# Agent Attribution Logging

Agent Attribution Logging is a critical transparency mechanism within the `worktrees-hives` project that ensures every automated interaction with a Pull Request (PR) is clearly identified. Its primary purpose is to identify which automation stack or agent platform performed an action and, when a code fix is involved, to provide a direct link to the specific commit SHA that landed the change.

This system is governed by non-negotiable safety rules that require every PR comment and commit message to include agent identification. This ensures that human reviewers can distinguish between human and automated activity, trace fixes to their source, and maintain a clear audit trail of an agent's work during [Babysit Cycles](#babysit-cycle-orchestration).
Sources: [python/src/worktrees_hives/attribution.py:5-9](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/attribution.py), [AGENTS.md:85-88](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [REVIEW.md:21-23](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md)

## Attribution Logic and Data Structures

The attribution system is built around configurable templates and data classes that handle the formatting and placement of identification strings.

### Key Components

*   **AttributionConfig**: A frozen dataclass that stores the configuration for how an agent identifies itself. It includes the `agent_id` (e.g., "worktrees-hives agent"), whether to include the commit SHA on fixes, and the placement of the attribution string.
*   **AttributionPlacement**: An Enum that determines if the attribution appears as a **HEADER** or a **FOOTER** in the generated reply.
*   **ReplyTemplate**: A structure that combines the main reply body with the attribution configuration and optional commit SHA to render a final, formatted string.

Sources: [python/src/worktrees_hives/attribution.py:18-62](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/attribution.py)

### Configuration Fields

| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `agent_id` | `str` | `"worktrees-hives agent"` | The identity line used in replies. |
| `include_sha_on_fix` | `bool` | `True` | If true, appends "fixed in [SHA]" when a commit is provided. |
| `placement` | `AttributionPlacement` | `FOOTER` | Position of the attribution (header or footer). |

Sources: [python/src/worktrees_hives/attribution.py:35-43](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/attribution.py), [python/tests/test_attribution.py:20-23](https://github.com/rmems/worktree-hive/blob/main/python/tests/test_attribution.py)

## Data Flow for Automated Replies

When an agent or the orchestrator needs to post a comment or reply to a review thread, the attribution logic follows a structured rendering process.

```mermaid
flowchart TD
    Start[Generate Reply Body] --> BuildTemplate[Initialize ReplyTemplate]
    BuildTemplate --> CheckFix{Is Code Fixed?}
    CheckFix -- Yes --> AddSHA[Include Commit SHA]
    CheckFix -- No --> NoSHA[Agent ID Only]
    AddSHA --> FormatAttr[format_attribution]
    NoSHA --> FormatAttr
    FormatAttr --> Render[Render Full Text]
    Render --> Placement{Placement?}
    Placement -- Header --> OutHeader[Attribution + Separator + Body]
    Placement -- Footer --> OutFooter[Body + Separator + Attribution]
```
The diagram shows how the project combines the reply content with agent metadata and commit hashes based on the configured placement.
Sources: [python/src/worktrees_hives/attribution.py:73-108](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/attribution.py)

## Safety Invariants and Rules

The project enforces specific attribution requirements to maintain safety and auditability.

*   **SHA Inclusion**: Every post-fix reply must include the pushed SHA. For example: `Grok Build agent: fixed in abc1234`.
*   **Post-Push Requirement**: Review replies are only posted *after* a successful push to the remote repository.
*   **Cycle Completion**: When a babysit cycle ends, the final status report must include agent attribution alongside the fix count and residual issues.
*   **Commit Attribution**: Every commit message generated by an agent must include the agent's identification.

Sources: [AGENTS.md:21-22](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md), [REVIEW.md:124-128](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md), [SKILL.md:65-70](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## Implementation Examples

### Formatting a Fix Reply
When a code fix is applied, the `format_attribution` function generates a string that links the agent to the specific work performed.

```python
# python/src/worktrees_hives/attribution.py:65-79

def format_attribution(
    config: AttributionConfig,
    commit_sha: str | None = None,
) -> str:
    if commit_sha:
        return f"{config.agent_id}: fixed in {commit_sha}"
    return config.agent_id
```

### Rendering with Separators
For thread replies, the project uses a standard separator (`---`) to distinguish the message from the attribution metadata.

```python
# python/src/worktrees_hives/attribution.py:99-108

separator = "\n---\n" if self.is_thread_reply else "\n"
placement = AttributionPlacement.coerce(self.attribution_config.placement)

if placement == AttributionPlacement.HEADER:
    return f"{attribution}\n{separator}{self.body}"
return f"{self.body}\n{separator}{attribution}"
```
Sources: [python/src/worktrees_hives/attribution.py:65-79](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/attribution.py), [python/src/worktrees_hives/attribution.py:99-108](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/attribution.py)

## Integration with Babysit Cycles

The `BabysitCycle` uses attribution to communicate progress to the human operator. When a review thread is resolved, the orchestrator automatically appends the attribution string to the reply and the resolution action.

```mermaid
sequenceDiagram
    participant B as BabysitCycle
    participant W as Worker Agent
    participant GH as GitHub API
    B->>W: Request Code Fix
    W-->>B: Return Pushed SHA
    Note over B: Render ReplyTemplate
    B->>GH: POST reply (Body + SHA + Agent ID)
    B->>GH: Resolve Review Thread
```
The sequence shows the transition from code modification to the final attributed reporting in the PR conversation.
Sources: [python/src/worktrees_hives/babysit.py:448-467](https://github.com/rmems/worktree-hive/blob/main/python/src/worktrees_hives/babysit.py), [SKILL.md:96-105](https://github.com/rmems/worktree-hive/blob/main/SKILL.md)

## Conclusion

Agent Attribution Logging is the primary tool for maintaining visibility into automated workflows. By standardizing how agents identify themselves and their work (via commit SHAs), the `worktrees-hives` project ensures that all automated actions are traceable, auditable, and easily distinguishable from human contributions within the GitHub and project tracking environments.
Sources: [REVIEW.md:124-128](https://github.com/rmems/worktree-hive/blob/main/REVIEW.md), [AGENTS.md:85-88](https://github.com/rmems/worktree-hive/blob/main/AGENTS.md)

---

*Last updated: 2026-08-01*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Cubic AI Wiki (https://www.cubic.dev/wiki/rmems/worktree-hive) · package tip `bc29291` (main @ 0.1.0)*
