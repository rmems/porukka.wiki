# Job Discovery & Partitioning

> [!NOTE]
> **This flow no longer exists as a `writ` command.** The scaffold-era hive verbs
> (`discover`, `add`, `check`, `check-all`, `list`) were removed with the Python
> orchestration layer (#144). This page documents the current operator flow and the
> retired Python-era discovery design as history.

## Current flow: discover with host tools

Work discovery is done with host GitHub/Linear tools (or GitHub MCP), not with `writ`:

1. The operator finds eligible work (GitHub issues/PRs) under operator-configured owners.
2. The operator creates an isolated worktree: `writ worktree create --repo … --start-point … --schema-version 2 owner repo job-id branch`.
3. A worker agent implements the change inside that worktree and branch.
4. The PR is opened via `writ gh-safe`, optionally handed to the installed companion `babysit-pr` skill for interactive monitoring.
5. A human merges. The runtime never merges.

## Owner scoping (operator policy)

The intended contract: repository access is controlled by a configured owner allowlist (`WRIT_ALLOWED_OWNERS`), deny-by-default for multi-owner discovery. There is no built-in default org; operators supply the owners they manage.

> [!WARNING]
> This is **policy text only** — `WRIT_ALLOWED_OWNERS` has no reader anywhere under
> `crates/`, so it is not enforced in code. Do not rely on it as an access control.
> Tracked in [#146](https://github.com/rmems/writ/issues/146).

## Retired: Python discovery design (pre-v0.2.0)

The removed Python layer (`python/src/worktrees_hives/discover.py`, `claim.py`) scanned configured owners via `gh`, filtered issues/PRs by labels or milestones, and "claimed" them by deriving a job ID and creating a sandboxed worktree. It was fail-closed: no multi-owner discovery without an explicit allowlist.

That design is retired. Do not expect `discover`/`add` commands, `DiscoveryResult` structures, or a `ClaimManager` in the current tree.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
