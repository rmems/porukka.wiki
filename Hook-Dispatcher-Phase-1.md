# Hook Dispatcher (Phase 1)

`writ hook` is an **optional** Claude Code hook dispatcher (`crates/writ-core/src/hook.rs`). It reads one hook event as JSON on stdin. Exit **0** allows (or is a no-op); exit **2** blocks with `writ hook: [CODE] message` on stderr. Claude Code treats a PreToolUse exit 2 as blocking even if another hook returns `permissionDecision: "allow"`.

> [!IMPORTANT]
> Since #199, worktree lifecycle is **harness-owned**. `WorktreeCreate` / `WorktreeRemove` no longer create or remove worktrees; they only update coordination records, and `writ install` no longer installs them. Whether the live two-hook burn-in on [#124](https://github.com/rmems/writ/issues/124) ran is **unverified** (#227). Do not run `writ install` against a shared settings file while that is the case.

## Events

| Event | Behavior at `ce57005` |
|---|---|
| `PreToolUse` | Only the `Bash` tool is checked. The command text is parsed for `git`/`gh` invocations, and each runs through the same `SafeGitCommand` / `SafeGhCommand` checks as `git-safe` / `gh-safe`. For `git merge` / `pull`, the dirty-tree check runs in the directory the command will actually use (`-C` or the event `cwd`); if that cannot be determined, or `--git-dir`/`--work-tree`/`--namespace` overrides it, the hook fails closed with `MERGE_BLOCKED`. Unparseable git/gh text blocks with `SUBCOMMAND_NOT_ALLOWED`. Non-Bash tools pass. |
| `WorktreeCreate` | Coordination-only. If `worktree_path` names an existing git checkout, it is registered (job id from `name`/`worktree_name`, else the directory name) and the canonical path is printed on stdout. Missing, nonexistent, or non-git paths produce no stdout and exit 0 so native creation proceeds. |
| `WorktreeRemove` | Coordination-only. Releases the lease row for `worktree_path`; never deletes files or branches. A missing path is a no-op. |
| `SubagentStart` / `SubagentStop` | Upsert / retire a row in the `agents` table (creating `leases.db` if absent). |
| Anything else | Exit 0, no decision. |
| Malformed JSON | Exit 2 (fail closed). |

The owner allowlist used by the hook is the CLI `--allowed-owners` value when given, else `WRIT_ALLOWED_OWNERS` (#196).

## `writ install`

```bash
writ install [--settings <path>] [--writ-bin <path>]
```

Idempotently writes the writ hook block into Claude Code settings (default `.claude/settings.json` in the current directory). It registers:

- `PreToolUse` with matcher `Bash` and two command hooks gated on `Bash(git *)` and `Bash(gh *)`
- `SubagentStart` and `SubagentStop`

It does **not** install `WorktreeCreate` / `WorktreeRemove`. Existing writ handlers for those events in an older settings file are left in place (not stripped) and are handled as coordination-only. The executable defaults to `WRIT_BIN`, then `writ` on `PATH`. Re-running is a no-op when the block is current. Install can dirty the checkout tree but never touches git metadata or lease rows.

## Contract tests

The repo's `docs/hook-boundary.md` lists what CI proves from fixture payloads (no live Claude Code session): fail-closed exit 2 on blocked commands, malformed JSON blocks, unknown events are no-ops, coordination-only worktree events, bare force vs `--force-with-lease`, remote PR actions admitted vs local checkout changes blocked, protected settings paths, and a false-positive corpus of ordinary commands.

## Status

| Area | Today |
|---|---|
| `writ hook` dispatcher | Implemented |
| `writ install` | Implemented (PreToolUse + SubagentStart/Stop) |
| Live two-hook burn-in (#124) | Unverified (#227) |
| Enforcement scope | Opt-in: applies only where the operator registers the hooks; not a recursive shell sandbox |

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
