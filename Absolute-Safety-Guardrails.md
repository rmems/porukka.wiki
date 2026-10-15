# Absolute Safety Guardrails

The non-negotiable rules from `AGENTS.md` at main @ `ce57005`. `AGENTS.md` is authoritative; this page summarizes it (full text: [AGENTS](AGENTS)).

## Core prohibitions

- **Preserve other workers' state.** Never seize a live assignment or discard another worker's checkout, branch, or uncommitted changes to make integration easier.
- **Never bare-force-push.** No `git push --force` / `git push -f`. Use `--force-with-lease` only for an authorized rewrite of your own branch after verifying the expected remote ref.
- **Stay in scope.** Keep edits within the assigned checkout and scope. Verify repository and branch identity before local mutation or publication.
- **Never fabricate.** No invented pushed SHA, successful check, completed handoff, or merge. A rejected push is not delivery.
- **Preserve commit attribution.** Do not rewrite another agent's commit solely to change credit. See [Agent Attribution Logging](Agent-Attribution-Logging).
- **Process stacked PRs bottom-up.**

## Local collaboration (allowed)

Merge, rebase, and cherry-pick compatible peer work into the assigned branch. Branch names are not a permission system. Resolve ordinary conflicts in the assigned checkout (`--continue`, `--abort`, `--quit`) and preserve uncommitted work. Writ's local merge helpers refuse dirty-tree integration with `MERGE_BLOCKED`; commit or stash first (#197).

Overlapping files across separate branches are a coordination signal: identify the owner, agree a split or handoff, and pick one integration owner. Keep that state in the existing lease store ([Coordination Claims & Handoff](Coordination-Claims-and-Handoff)).

## Remote GitHub merges

GitHub decides whether a remote operation is permitted. Writ does **not** maintain a second merge-approval protocol and does not ban remote PR merge, ready, update-branch, auto-merge, or merge modes (#221). Admission through a writ helper is **not** operator authorization: merge only when the user or an established automation policy authorized it. A request to implement or review a PR does not authorize merging it.

## Force-with-lease checklist

Before an authorized `--force-with-lease` push, verify the assigned branch, the intended remote, and the exact remote ref. Stop on an unexpected peer push until it is reconciled. Never rewrite shared history merely to simplify review.

## Pre-edit checklist

Confirm the intended repository, assigned checkout, and branch; inspect existing changes and peer ownership. Work in that checkout and reuse it when safe. Resolve genuine ownership collisions or destructive/out-of-scope steps before proceeding; ordinary local conflicts and stale primary checkouts are recoverable. A branch need not equal the remote base before an edit.

## What Rust enforces (when its helpers are used)

| Check | Code |
|---|---|
| Bare `--force` / `-f`, `+refspec`, `--mirror`, push `--delete` / `:ref`, push `--prune` | `BARE_FORCE_PUSH` |
| Local `merge` / `pull` with uncommitted work; `gh pr checkout` and other local-checkout-changing `gh` forms; `git mergetool` | `MERGE_BLOCKED` |
| Expected-branch mismatch (when `--expected-branch` is given; required for direct mutating git under `supervisor run`) | `BRANCH_MISMATCH` |
| Repository owner not in the configured allowlist | `OWNER_NOT_ALLOWED` |

Full list: [Error Handling Matrix](Error-Handling-Matrix). These checks apply only where commands are routed through `writ` or its optional hooks.

## Retired rules

| Retired rule | Retired by |
|---|---|
| Runtime "never merge" gate (`git merge`, `gh pr merge`, `ready`, `update-branch` blocked; `gh api` excluded) | #197 (local merge), #221 (remote `gh` forms); `gh api` allowlisted with owner checks in #221 |
| Human-authorized one-shot merge protocol for the primary agent | #197 |
| Ban on locally merging peer/stacked branches | #197 |
| "GitHub MCP first" rule and mandatory routing of mutations through `writ` | #221 (removed from `AGENTS.md`); ADR 0001 also lists mandatory mutation routing as retired |
| Prompt-only fix cap. Unbounded fix loops remain a named failure class (F2); lease budgets are planned in [#167](https://github.com/rmems/writ/issues/167) | #144 |

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
