# Commands Reference

Implemented `writ` surface (`writ --help` is authoritative).

| Command | Status | Operator meaning |
|---|---|---|
| `writ status` / `writ jobs` | Implemented (read-only) | Show watched jobs. Empty unless an external process wrote the state file. See [Status Schema](Status-Schema) |
| `writ git-safe …` | Implemented | Run a git command after the allowlist and, for mutations, expected-branch checks |
| `writ gh-safe …` | Implemented | Run a `gh` command after the allowlist. Merge operations are rejected |
| `writ supervisor run --timeout <secs> …` | Implemented | Spawn a child with wall-clock timeout. Unix kills the process group; Windows kills only the direct child (grandchildren may survive) |
| `writ worktree create\|list\|remove\|prune` | Implemented | Isolated worktree lifecycle. `create` requires `--schema-version 2` and `--start-point` |
| `writ worktree create … --pr-number <n>` | Implemented | Import a fork PR head: materialize `refs/pull/<n>/head` into `refs/writ/import`, peel to a commit, require equality with the expected object ID before any worktree mutation |
| `writ --json` | Implemented | Version-1 JSON envelopes on stdout; diagnostics on stderr. See [V1 JSON Contract Protocol](V1-JSON-Contract-Protocol) |
| `writ hook` | Implemented (Phase 1) | Dispatch a Claude Code hook event from JSON on stdin. Admits `PreToolUse` (Bash `git`/`gh` only), `WorktreeCreate`, `WorktreeRemove`, `SubagentStart`/`SubagentStop`. See [Hook Dispatcher (Phase 1)](Hook-Dispatcher-Phase-1) |
| `writ install [--settings …] [--writ-bin …]` | Implemented (Phase 1) | Idempotently write the writ hook block into Claude Code settings |

JSON envelopes look like:

```json
{"ok":true,"schema_version":1,"command":"cli.bootstrap","data":{},"error":null}
```

Policy rejections print to stderr and exit **2** (they do not wrap a JSON envelope):

```console
$ writ --json git-safe push --force
writ: policy violation [BARE_FORCE_PUSH]: bare --force/-f is not allowed; use --force-with-lease only

$ writ --json gh-safe pr merge 1
writ: policy violation [MERGE_BLOCKED]: `gh pr merge` is not allowed
```

## Worktree create signature

```bash
writ --json worktree create --schema-version 2 \
  --repo /path/to/repo --start-point origin/main \
  acme example-org job-42 hive/issue-42-example
```

Positional args: `<owner> <repo_name> <job_id> <branch>`. `--repo` is the base repository root. `--start-point` is required at schema version 2 — there is no ambient-`HEAD` fallback; unqualified names that exist under more than one Git DWIM namespace (e.g. `refs/heads/collision` and `refs/tags/collision` at different commits) **fail closed** (#173).

## Removed hive verbs

Milestone A skill stubs used these names. They are **not** commands in `writ` or [`SKILL.md`](SKILL). Do not invoke them.

| Old verb | Was supposed to mean | Use instead |
|---|---|---|
| `discover` | Show candidate issues/PRs under allowlisted owners | Host GitHub/Linear tools; operator-configured owners only (#146) |
| `add` | Enqueue issues/PRs into the hive | Create an isolated worktree with `writ worktree create` |
| `check` | One maintenance/fix cycle in the current context | Worker flow in `SKILL.md` + `writ git-safe` / `writ gh-safe` |
| `check-all` | Orchestrated cycles across the hive | Host orchestrator; no hive runtime in this repo |
| `list` | Show hive items / workers | `writ status` / `writ jobs` / `writ worktree list` |

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
