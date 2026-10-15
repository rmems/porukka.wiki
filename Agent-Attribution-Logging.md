# Agent Attribution Logging

Two related things: **commit attribution** (who wrote a commit, per `AGENTS.md`) and **reply attribution** (which automation stack posted a PR reply or coordination message, rendered by `writ attribution format` in `crates/writ-core/src/attribution.rs`).

## Commit attribution semantics

- The primary Git **author** identifies the responsible contributor.
- **`Co-authored-by`** credits an additional contributor; on its own it does not prove the primary author.
- **`Agent`** identifies the coding agent. Every Codex-authored commit carries exactly:

```text
Agent: Codex
Co-authored-by: Codex <noreply@openai.com>
```

- Audit only commits reachable from the submitted PR head and not its base; exclude synthetic review merges and test fixtures.
- Preserve attribution: do not rewrite another agent's commit solely to change credit.
- Never fabricate a pushed SHA, a successful check, a completed handoff, or a merge. A rejected push is not delivery.

## Reply attribution

Automated review-thread replies, optional PR summary comments, and peer coordination messages identify the automation stack, and — when they discuss pushed work — the real commit SHA. Attribution is transparency, not GitHub App impersonation, and it does not change Git `user.name` / `user.email`. The formatter is optional.

- Post a review-fix reply only **after** a successful push, with that pushed SHA.
- Intent, dependency, overlap/help, handoff, and conflict messages may go out before any push and carry no SHA.
- Do not merge, approve, or auto-resolve a thread as a side effect of replying.

### `writ attribution format`

| Flag | Meaning |
|---|---|
| `--body` (required) | Reply text |
| `--agent-id` | Identity line for this reply; overrides the env default |
| `--commit-sha` | Real SHA of committed/pushed work; renders `: fixed in <sha>`. Always rendered when passed |
| `--placement footer\|header` | Where the identity line goes (default footer) |
| `--task`, `--branch`, `--session` | Real task, branch, and session identity when they exist |
| `--pr-comment` | PR-level comment layout (blank line instead of `---`) |

Human mode prints the body to post; `--json` wraps it in a v1 envelope with `command: attribution.format`.

### Environment

| Env | Default | Purpose |
|---|---|---|
| `WRIT_AGENT_ID`, else `WRIT_ATTRIBUTION` | `writ agent` | Identity line; empty values fall back to the default |
| `WRIT_TASK_ID` | omitted | Task id |
| `WRIT_BRANCH` | omitted | Assigned branch |
| `WRIT_SESSION_ID` | omitted | Session id |
| `WRIT_INCLUDE_SHA_ON_FIX` | `true` | Callers intend to attach a SHA after code fixes |
| `WRIT_ATTRIBUTION_PLACEMENT` | `footer` | `footer` or `header` |

Suggested platform labels follow `{platform}: writ agent` (e.g. `Claude Code: writ agent`, `Codex: writ agent`) so the line keeps one colon when `: fixed in <sha>` is appended.

Example (footer, after a successful push):

```text
Fixed the branch check and added the mismatch regression test.

---
writ agent: fixed in abc1234
```

Full templates: [SKILL](SKILL) → Reply attribution.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
