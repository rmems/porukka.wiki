# Safe Subagent Prompts

Worker prompts keep spawned subagents inside the safety boundary. The template below is from [`SKILL.md`](SKILL) (platform-neutral worker prompt template); adapt it to the host platform but preserve the invariants.

## Platform-neutral worker prompt template

```text
SAFETY RULES (non-negotiable):
- NEVER merge a PR or invoke any merge API/CLI
- NEVER locally merge another PR or stacked/peer branch
- NEVER use bare `git push --force` or `git push -f`
- `git push --force-with-lease` is allowed only for rebasing your own branch
- NEVER edit files outside your assigned worktree
- One writable worker per assigned worktree and branch
- Before editing, verify: worktree path, branch name, clean assigned state, and remote alignment; exact remote-base equality applies only to a newly created unpublished branch, while a published branch must match its expected upstream relationship
- Repair a clean bootstrap source or unpublished verified-base alignment; abort on unsafe identity or path mismatch
- After the first tested implementation and before publication, obtain one independent risk-matched review; add review only for a named high-risk boundary or an actual finding
- After pushing, reply with SHA and agent attribution
```

Worker prompts remain strictly non-merging. **Do not forward the primary agent's merge authorization to a worker or subagent.**

## Final status guidance

When handing off a pull request, report:

- **PR status:** Open / Ready for review / Blocked
- **Residual issues:** List of unresolved CI failures, review comments, or blockers
- **Agent attribution:** Every PR comment and commit message includes agent identification

A worker must not claim it merged the PR. If the PR appears merged, report "PR was merged by a human" and stop.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
