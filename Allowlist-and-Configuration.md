# Allowlist & Configuration

Writ's GitHub helpers check explicit repository targets against an **operator-configured owner allowlist** (`crates/writ-core/src/owners.rs`). GitHub permissions still authorize the remote action; the allowlist only stops writ helpers from targeting owners the operator did not configure.

> [!NOTE]
> The earlier wiki warned that `WRIT_ALLOWED_OWNERS` had no reader under `crates/`. That is no longer true: enforcement landed in `writ-core` (#191, [#146](https://github.com/rmems/writ/issues/146)) and the hook dispatcher honours the CLI `--allowed-owners` value (#196).

## Configuring owners

| Source | Notes |
|---|---|
| `--allowed-owners acme,example-org` | Global CLI flag; overrides the env vars when present. An empty value still denies |
| `WRIT_ALLOWED_OWNERS=acme,example-org` | Comma-separated |
| `WH_ALLOWED_OWNERS` | Legacy fallback |
| Explicit owners at the library API | Per-call lists |

There is no built-in default organization. An empty or unset list **denies** owner-taking operations rather than permitting them.

## What is checked

| Surface | Check |
|---|---|
| `gh-safe` / hook / supervised `gh` | `-R` / `--repo` in any pflag spelling, `GH_REPO`, `repo clone` targets, and literal owners in `gh api` paths (`repos/OWNER/REPO/…`, `orgs/OWNER/repos`, `users/OWNER/repos`, including `api.github.com` URLs) |
| `worktree create` (deprecated) | The `owner` argument |
| `coord` verbs | The job `OWNER` (and `--to-owner` for `send`); `coord list` needs a non-empty list |
| `lease inspect` / `reconcile` | The `OWNER` argument |
| `watchlist check` / `check-all` | Disallowed owners are filtered before probing; denials become `github:owner_not_allowed:<repo>` residuals |

Owners hidden in placeholder expansion, GraphQL node IDs, opaque request bodies, or other API endpoint families are **outside** the inference. URL scheme and DNS hostname matching are case-insensitive; ports, userinfo, and a trailing dot do not hide the host; malformed HTTP authorities are rejected. Comparison uses the same normalization as `github_repo_slugs_match`, so `Acme/Repo` and `github.com/acme/repo` agree. Host MCP calls are not covered.

Failures are `OWNER_NOT_ALLOWED` (exit 2).

## Local integrity rules (summary)

| Category | Admitted | Rejected |
|---|---|---|
| Pushing | `--force-with-lease` | bare `--force` / `-f`, `+refspec`, `--mirror`, `--delete`, `--prune`, `--all` |
| Pulling | `--rebase`, `--ff-only` | merge-style `pull` |
| Local integration | `merge` / `cherry-pick` / `rebase` into the assigned branch with a clean tree | `merge` / `pull` over uncommitted work; `mergetool` |
| Remote PR actions | `gh pr merge`, `ready`, `update-branch`, reviews (GitHub decides) | `gh pr checkout`; `pr merge/close` that deletes the local branch |

Details: [Safe Git Execution Policy](Safe-Git-Execution-Policy).

## Other configuration

| Purpose | Default | Override |
|---|---|---|
| Lease store | platform user-data `writ/leases.db` | `WRIT_LEASE_PATH` |
| Watched state (legacy reader) | platform user-data `writ/watched.json` | `WRIT_STATE_PATH`, else `WH_STATE_PATH` |
| Deprecated managed-worktree root | platform user-data `writ/worktrees` | `WRIT_WORKTREE_BASE`, else `WH_WORKTREE_BASE` |
| Rust binary | `writ` on `PATH` | `WRIT_BIN` |
| Supervisor timeouts | see [Process Supervision](Process-Supervision) | `WRIT_SUPERVISOR_*` |
| Attribution identity | `writ agent` | `WRIT_AGENT_ID`, `WRIT_ATTRIBUTION`, and others — see [Agent Attribution Logging](Agent-Attribution-Logging) |

See [Runtime Paths & Data Dirs](Runtime-Paths-and-Data-Dirs).

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
