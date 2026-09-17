# Allowlist & Configuration

The **Allowlist & Configuration** system is the primary security boundary for controlling repository access and agent behavior. Agents operate only within authorized scopes and adhere to strict safety invariants such as never-merge and constrained force-pushing. Hard enforcement lives in `writ-core`; the skill layer carries only portable guidance.

## Repository access control (owner allowlist)

Access to GitHub repositories is intended to be controlled by a configured owner allowlist, deny-by-default.

- **Environment variable:** `WRIT_ALLOWED_OWNERS` accepts a comma-separated list of authorized GitHub owners (e.g. `acme,example-org`).
- **Deny-by-default:** an empty allowlist denies multi-owner discovery/scheduling rather than permitting it. There is no built-in default org; operators supply the owners they manage.

> [!WARNING]
> **`WRIT_ALLOWED_OWNERS` has no reader anywhere under `crates/`.** It was enforced in
> the Python layer this repository removed (#144), so owner scoping is presently a stated
> requirement with **no code behind it**. Do not rely on it as an access control. Treat it
> as an operator policy until [#146](https://github.com/rmems/writ/issues/146) lands.

## Hard safety invariants (enforced in Rust)

Certain operational rules are non-negotiable and enforced at the Rust core level (`writ-core`) so a malformed prompt or orchestrator bug cannot bypass them.

### The never-merge policy

Agents are strictly prohibited from merging pull requests. Blocked at the process boundary:

- **Blocked CLI commands:** `gh pr merge`, `gh pr merge --auto`, `git merge`, `git mergetool`.
- **Blocked API endpoints:** REST `PUT /repos/.../merge` and GraphQL `mergePullRequest`.
- The `gh api` command is entirely excluded from the allowlist to prevent bypassing gates via REST/GraphQL merge endpoints.

The **only** merge path is the primary interactive agent's human-authorized one-shot merge through the host connector, under the [protocol](Absolute-Safety-Guardrails#human-authorized-one-shot-merge-protocol) in `AGENTS.md`. Editing policy, approving code changes, or asking an agent to monitor a PR does not authorize a merge.

### Git mutation restrictions

| Category | Permitted | Forbidden |
|---|---|---|
| **Pushing** | `git push --force-with-lease` (own branch only) | `git push --force`, `git push -f` |
| **Pulling** | `git pull --rebase`, `git pull --ff-only` | Standard merge-style `git pull` |
| **History** | Rebasing feature branches | Any automated merge commits |

The allowlist also scans for combined short clusters (e.g. `git push -fu`), force-push refspecs prefixed with `+` (e.g. `git push origin +main`), and the `--mirror` flag.

## Operational configuration

| Purpose | Default | Override |
|---|---|---|
| Worktree root | platform user-data `writ/worktrees` | `WRIT_WORKTREE_BASE`, else legacy `WH_WORKTREE_BASE` |
| Job worktree | `{worktree root}/{owner}/{repo}/{job_id}` | Derived only; must remain sandboxed |
| Watched state | platform user-data `writ/watched.json` | `WRIT_STATE_PATH`, else legacy `WH_STATE_PATH` |
| Rust binary | `writ` on `PATH` | `WRIT_BIN` |

If the new `writ` data root is absent and a pre-rename `worktrees-hives` root still exists, the path resolver keeps using the legacy root so an upgrade does not hide existing state. That is a read/fallback, not an automatic directory move.

See [Runtime Paths & Data Dirs](Runtime-Paths-and-Data-Dirs) for the full resolution rules.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
