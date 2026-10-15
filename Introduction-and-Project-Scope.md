# Introduction & Project Scope

`writ` is a **Rust-first, provider-neutral coordination layer for parallel coding agents**. Cursor, Claude Code, Codex, and similar harnesses already spawn workers and give each one an isolated checkout. What they do not share is coordination: who owns which task, branch, and worktree; what paths each worker intends to touch; who is blocked on whom; and how to hand work off without losing WIP. `writ` supplies that layer.

## What writ does

- **Identity and ownership.** Registers checkouts, branches, heads, and agents in a shared SQLite store (`leases.db`) and tracks ownership with lease rows. See [Lease Store & Crash Recovery](Lease-Store-and-Crash-Recovery).
- **Visibility.** `writ status` / `writ jobs` (v2 snapshot) and `writ watchlist` show live collaboration state. Declared paths surface overlap early; overlap on separate branches is advisory, not a freeze.
- **Communication.** `writ coord` records intent, overlap, help, dependency, blocker, handoff, and ack messages. See [Coordination Claims & Handoff](Coordination-Claims-and-Handoff).
- **Recovery.** Pauses, timeouts, and stale leases are handoff events that preserve WIP and branch history.
- **Local integration.** `git merge`, `rebase`, and `cherry-pick` of peer work into the assigned branch are normal collaboration tools (#197).
- **Bounded execution.** `writ supervisor run` contains child processes with hard, idle, and grace timeouts. See [Process Supervision](Process-Supervision).

## What writ does not do

- **Own worker lifecycles.** Harnesses create and delete checkouts. `writ worktree register` records one; it never creates, moves, fetches, resets, or deletes it. The old managed lifecycle (`worktree create|remove|prune`) is deprecated (#199).
- **Assign work.** Task decomposition and scheduling belong to the manager agent and the tracker.
- **Replace GitHub or Linear.** GitHub is the source, PR, review, checks, and protected-branch merge authority. Linear is optional (#205).
- **Act as a sandbox or a merge authority.** Helpers and hooks are opt-in, do not recursively inspect host scripts or opaque API payloads, and do not form a second GitHub permission system.
- **Coordinate across hosts.** SQLite coordination is same-host only.

## Product status (from README at `ce57005`)

| Area | Today |
|---|---|
| `writ` CLI (`git-safe`, `gh-safe`, `worktree`, `supervisor`, `status`, `attribution`) | Implemented |
| Checkout registration (`worktree register/unregister/inspect/list`) | Implemented; managed `create`/`remove`/`prune` deprecated |
| Claude Code hook dispatcher / `writ install` | Implemented; live burn-in status unverified ([#124](https://github.com/rmems/writ/issues/124), see #227) |
| SQLite lease store, agent registry, crash consistency | Implemented |
| Same-host claims / messages, declared paths, handoff | Implemented |
| Path-scoped admission, lease budgets | Planned ([#167](https://github.com/rmems/writ/issues/167)) |
| Owner-allowlist enforcement | Enforced in `writ-core` ([#146](https://github.com/rmems/writ/issues/146), #191) |

## Repository structure

```text
.
├── AGENTS.md          # Authoritative contribution and safety contract
├── CLAUDE.md          # Claude-specific delegation notes (defers to AGENTS.md)
├── CONTRIBUTING.md    # Issue templates and canonical labels
├── REVIEW.md          # PR lifecycle and review checklist
├── SKILL.md           # Portable agent procedure (guidance, not a security boundary)
├── crates/
│   ├── writ/          # CLI adapter (main.rs, coord.rs, lease.rs, watchlist.rs, store.rs)
│   └── writ-core/     # Library: checkout, lease, coord, git_safe, hook, supervisor,
│                      #   timeout_policy, watchlist, ci_taxonomy, attribution, status …
├── docs/
│   ├── adr/           # ADR 0001
│   ├── workflows/     # Task → tested commit; tested commit → PR handoff
│   ├── examples/      # Captured JSON envelopes
│   ├── cli-contract.md, status-schema.md, watchlist-schema.md,
│   ├── timeout-policy.md, ci-taxonomy.md, hook-boundary.md, install.md
├── scripts/           # install-skill.sh
└── .github/workflows/ # rust.yml, security.yml, actionlint.yml, release.yml
```

## Non-negotiable safety (AGENTS.md)

- Preserve another worker's checkout, branch, and uncommitted changes; never seize a live assignment.
- Never bare `git push --force` / `-f`; `--force-with-lease` only for an authorized rewrite of your own branch.
- Keep edits within the assigned checkout and scope; verify repository and branch identity first.
- Never fabricate a pushed SHA, a passing check, a completed handoff, or a merge.
- Preserve commit attribution.
- Process stacked PRs bottom-up.

See [Absolute Safety Guardrails](Absolute-Safety-Guardrails).

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
