# Safe Subagent Prompts

Worker prompts keep spawned subagents in scope. The current template in [`SKILL.md`](SKILL) is deliberately compact: give each worker the task, owned files, checkout, branch, tests, dependencies, and integration owner, then a short rule block.

## Platform-neutral worker prompt template (SKILL.md @ `ce57005`)

```text
Work only in your assigned checkout and scope; preserve existing WIP.
Coordinate overlap and handoffs. Integrate compatible peer commits locally.
Keep direct local mutations bound to the intended branch; never bare-force-push.
Use focused tests, and report observed results and residuals truthfully.
Publish checkpoints when authorized; distinguish them from reviewed readiness.
Identify your agent and use the real pushed SHA when reporting a pushed fix.
```

> [!NOTE]
> The previous long template ("NEVER merge a PR or invoke any merge API/CLI", "NEVER locally merge another PR or stacked/peer branch", exact-base alignment repair, "do not forward merge authorization") was replaced. Local peer integration is now expected (#197), and remote merges are governed by GitHub plus operator authorization rather than a writ ban.

## What still holds

- One independent writer per checkout and branch; read-only helpers need no worktree.
- Never bare `git push --force` / `-f`; `--force-with-lease` only for an authorized rewrite of your own branch.
- Report a pushed SHA only after the remote accepted it; never invent one.
- A request to implement or review a PR does not by itself authorize merging it.

## Final status guidance

When handing off a PR, report:

- **PR status:** Open / Ready for review / Blocked
- **Residual issues:** unresolved CI failures, review comments, or blockers
- **Agent attribution:** automated PR comments and thread replies use the `writ attribution format` templates

A worker or monitoring agent reports PR status truthfully and does not take credit for merges performed by another actor.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
