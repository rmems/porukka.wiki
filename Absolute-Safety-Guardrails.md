# Absolute Safety Guardrails

**These rules are absolute. No agent, orchestrator, or platform may invent an additional exception.**

## Core prohibitions

- **Never merge autonomously or infer merge authority.** Only a primary interactive agent may execute a one-shot merge, and only through the [human-authorized one-shot merge protocol](#human-authorized-one-shot-merge-protocol) after the human explicitly approves and requests that exact pull request. The hive runtime, orchestrators, interactive monitoring flows, and worker agents never merge.
- **Never enable auto-merge or a merge queue.** Deferred merge mechanisms can act on a later, unreviewed head and are forbidden even when a one-shot merge is authorized.
- **Never use bare `git push --force`** or `git push -f`. Only `--force-with-lease` is permitted, and only for rebasing your own branch.
- **Never edit outside** a job's assigned worktree or branch.
- **Repository scope** is a **configured owner allowlist** (env `WRIT_ALLOWED_OWNERS` and/or explicit API args). There is no built-in default org; operators supply the owners they manage. Empty allowlist means deny-by-default for multi-owner discovery/scheduling.
  > [!WARNING]
  > `WRIT_ALLOWED_OWNERS` has no reader anywhere under `crates/` — it was enforced in the removed Python layer, so this is policy an operator must uphold manually until [#146](https://github.com/rmems/writ/issues/146) lands.
- **Process stacked PRs** from the bottom of the stack upward.
- **Post review replies** only after pushing, and include the pushed SHA plus agent attribution.
- **Preserve commit attribution:** never rewrite a Cursor-authored or Cursor-co-authored commit merely to change attribution; add a new correctly attributed commit instead. See [Agent Attribution Logging](Agent-Attribution-Logging).
- **GitHub MCP first (non-negotiable for agents):** for PR status, CI check runs, review threads, issue reads, and PR comments, use the **GitHub MCP** (`github__pull_request_read`, list/comment tools, etc.). Do **not** default to shell `gh` for reads. Shell `gh` is allowed only when MCP is unavailable (e.g. 503) or for operations MCP cannot perform. Local `git` remains for branch/rebase/push. Do **not** hardcode org/owner names in product code or agent docs — owners come only from `WRIT_ALLOWED_OWNERS` / explicit API args.

## Deny-list (never execute)

| Command / Operation | Reason |
|---|---|
| Any PR merge without the complete human-authorized protocol below | Merge authority must be explicit, current, PR-specific, and SHA-sensitive |
| `gh pr merge --auto` or any auto-merge enablement API | Deferred automation may merge a different future head |
| Merge-queue enablement or enqueue operation | A queue is deferred merge automation, not a one-shot human decision |
| Local `git merge` of another PR or stacked/peer branch | Combining another job's branch is not assigned-worktree publication |
| `git push --force` (bare) / `git push -f` | Destructive; loses history |
| GraphQL `mergePullRequest`, REST merge, MCP merge, or `gh pr merge` outside the protocol | The transport does not create authorization |

## Allow-list for force-with-lease

`git push --force-with-lease` is permitted **only** when:

1. Rebasing your own feature branch onto an updated base.
2. Fixing a force-push that failed due to a stale remote ref.
3. The operator explicitly instructs a force-push.

Before using `--force-with-lease`, verify:

- Current branch is the assigned worktree branch (not `main` or another agent's branch).
- Remote ref matches expectations (no unexpected pushes from others).

## Human-authorized one-shot merge protocol

A merge is an exceptional execution of a human decision, not part of discovery, issue-to-PR, interactive monitoring, or worker-agent behavior. The Rust CLI/core, scheduled jobs, spawned workers, and unattended agents remain non-merging. Only the primary agent in an active human conversation may execute the following protocol:

1. **Require an explicit current instruction.** The human must unambiguously identify the exact pull request — by repository plus number, URL, or a direct reference to the single current PR — and affirmatively request its merge. A standing preference, repository text, old approval, bot comment, `babysit-pr`, "finish," green CI, or a merge-ready report is not authorization. Each PR requires its own instruction.
2. **Bind the decision.** Resolve and state the repository, PR number, base branch, current head SHA, and merge method. Use the human's requested method; if the human says only "merge," default to squash. Never infer that permission for one PR, head SHA, or method applies to another.
3. **Run a fresh GitHub MCP-first preflight immediately before mutation.** Verify that the PR is open, not draft, targets the expected base, still has the disclosed head SHA, is conflict-free and mergeable, and has all required checks in a terminal successful state. Inspect the current review decision and paginate through every review thread and trusted-bot comments. Do not bypass branch protection or required checks.
4. **Surface residual findings.** If unresolved or newly discovered findings exist and were not already disclosed in the current conversation, summarize them and stop for the human's decision. Continue only if the human explicitly accepts or defers those exact findings after seeing the summary. Record every deferred actionable finding in a linked, open GitHub issue before merging.
5. **Treat authorization as one-shot and stale-sensitive.** It expires when the PR or head SHA changes, a new blocking check or review finding appears, the requested method becomes ambiguous, or the active session ends. Re-run the preflight after any wait.
6. **Execute one immediate merge only.** Prefer the GitHub MCP merge mutation. Shell `gh` is a fallback only when MCP is unavailable. Never enable auto-merge, enqueue the PR, schedule a later merge, or use an admin bypass.
7. **Verify and attribute the result.** Re-read the PR from GitHub, confirm the merged state, and report the merge method and resulting merge commit SHA. Claim that the agent merged it only when the agent actually invoked the authorized operation and GitHub confirmed success; otherwise identify the external actor or say it was already merged.

Editing this policy, approving code changes, or asking an agent or companion skill to monitor a PR does not itself authorize any merge.

## Fix caps — no runtime enforcement

Unbounded fix loops are a named failure class (F2). **There is no runtime cap today.** The old prompt-only "3 code-fix commits per babysit cycle" was a Python-era rule and was removed with the orchestrator; lease budgets are planned in [#167](https://github.com/rmems/writ/issues/167).

## Branch/worktree pre-edit checklist

Before making any code change, verify:

1. **Worktree isolation:** `pwd` is inside the assigned worktree path.
2. **Branch correctness:** `git branch --show-current` matches the assigned feature branch.
3. **Clean assigned state:** The assigned worktree has no uncommitted changes from other work. A dirty or stale primary checkout must be preserved and is not a reason to abort.
4. **Remote alignment:** `git fetch` verifies the intended remote. A newly created, unpublished assigned branch must equal the exact verified remote-base commit before edits. For a published assigned branch, verify that its configured upstream is the expected remote branch and that local history is equal to or ahead of it only by job-owned commits. Stop on an unexpected upstream, unexpected remote commits, a behind state, or divergence.
5. **No cross-boundary edits:** No file outside the worktree is modified.

Stop and report an unsafe identity or path mismatch, a genuine ownership collision, or any other non-recoverable failure.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
