# Job Discovery & Partitioning

> [!NOTE]
> **There is no discovery command in `writ`.** The scaffold-era hive verbs (`discover`, `add`, `check`, `check-all`, `list`) were removed with the Python layer (#144). Today's `writ watchlist` subcommands are a read-only view over the lease store, not discovery. This page covers the current flow and keeps the Python design as history.

## Current flow

1. The operator or host harness finds work with host tools (GitHub, Linear, or the existing request). A tracker record is optional (#205).
2. The harness creates or reuses a checkout. Optionally `writ worktree register [PATH]` records it in the shared lease store (#199; managed `worktree create` is deprecated).
3. With the checkout registered (announce requires an active lease), the worker can announce intent: `writ coord announce OWNER REPO JOB_ID --agent AGENT [--intent TEXT] [--path P]…`. Declared-path overlap with other live claims is detected and reported but is advisory; it does not block — see [Coordination Claims and Handoff](Coordination-Claims-and-Handoff).
4. The worker implements, tests, pushes with `writ git-safe`, and opens or updates the PR with `writ gh-safe`.
5. `writ watchlist list` / `check-all` and `writ status` / `jobs` show the partitioned jobs read-only.

Partitioning is enforced by the lease store: one live lease per job id and per checkout path (`LEASE_CONFLICT`), with owner-generation fencing on handoff.

## Owner scoping

Repository scope is an operator-configured owner allowlist (`WRIT_ALLOWED_OWNERS`, legacy `WH_ALLOWED_OWNERS`, or `--allowed-owners`), deny-by-default. It is **enforced** in `writ-core` (#191, [#146](https://github.com/rmems/writ/issues/146)): `coord list` requires a non-empty allowlist, and `watchlist check` filters disallowed owners before probing GitHub. See [Allowlist & Configuration](Allowlist-and-Configuration).

## Retired: Python discovery design (pre-v0.2.0)

The removed Python layer (`python/src/worktrees_hives/discover.py`, `claim.py`) scanned configured owners via `gh`, filtered issues/PRs by labels or milestones, and "claimed" them by deriving a job ID and creating a sandboxed worktree. That design is retired: there are no `discover`/`add` commands, `DiscoveryResult` structures, or `ClaimManager` in the current tree.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
