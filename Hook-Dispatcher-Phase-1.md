# Hook Dispatcher (Phase 1)

`writ hook` is the Phase 1 Claude Code hook dispatcher (milestone M1, [#124](https://github.com/rmems/writ/issues/124)). It reads one hook event as JSON on stdin and admits it into the same Rust boundary as the CLI. **Exit 2 blocks** — Claude Code treats a blocking exit as non-overridable by another hook.

```text
Agent host (loads SKILL.md)
        |
        | hook JSON on stdin
        v
writ hook  ->  writ-core admission (same allowlists as git-safe/gh-safe)
        |
        | exit 0 = allow, exit 2 = block (reason on stderr)
        v
git / gh / OS
```

## Admitted events

| Event | What it does | Notes |
|---|---|---|
| `PreToolUse` | Admits only the `Bash` tool; parses the command text for `git`/`gh` invocations and runs them through the git-safe/gh-safe allowlists | Non-Bash tools pass through untouched (`Ok(())`) |
| `WorktreeCreate` | Creates an isolated worktree from the event's `name` (worktree/branch identity) and a hook-supplied start ref (`source_ref`, aliases: `sourceRef`, `start_point`, `base_ref`, `baseRef`) | Exact-base create: there is **no ambient `HEAD` fallback**. The admitted worktree path is printed as the last stdout line |
| `WorktreeRemove` | Releases the worktree lease and removes the worktree | Verified reclaim: the lease row keeps its identity so ownership can be proved on resume |
| `SubagentStart` / `SubagentStop` | Agent registry events | Handled; Phase 1 focus is admission |

## Admission control semantics

- **Verified reclaim:** `WorktreeCreate` writes a lease row; `WorktreeRemove` releases it without deleting the identity, so a later create can prove ownership of the worktree rather than being fooled by a same-named directory.
- **Missing `name` fails closed** with `WORKTREE_RESUME_UNPROVEN` — an existing worktree branch without a durable identity cannot be resumed.
- **Missing start ref fails closed** — exact-base creation requires the hook to supply the start ref; there is no fallback to whatever `HEAD` happens to be.
- **Lease store is a skeleton** (`leases.db` via rusqlite): grant/release plus reserved, nullable budget columns. Budget enforcement is [#167](https://github.com/rmems/writ/issues/167); the full MCP coordination store is M3.
- **Live Claude Code end-to-end burn-in is still outstanding** on #124.

## `writ install`

```bash
writ install [--settings <path>] [--writ-bin <path>]
```

Idempotently writes the writ hook block into Claude Code settings (default: `.claude/settings.json` in the current directory). The hook block registers:

- `PreToolUse` on `Bash(git *)` and `Bash(gh *)`
- `WorktreeCreate`, `WorktreeRemove`, `SubagentStart`, `SubagentStop`

The hook argv is stable: `writ hook`. The executable written into settings defaults to `WRIT_BIN`, then `writ` on `PATH`. Re-running install is a no-op when the block is already current (`InstallResult.changed == false`).

## Status vs the target design

| Area | Today (Phase 1) | Later |
|---|---|---|
| `writ hook` dispatcher | Shipped: admits PreToolUse (Bash git/gh), WorktreeCreate/Remove, SubagentStart/Stop | — |
| `writ install` | Shipped: writes the hook block | — |
| SQLite lease store | Skeleton: grant/release + reserved budget columns | Budget enforcement (#167); MCP coordination (M3) |
| Unbypassable enforcement | Opt-in: applies only where the operator registers the hooks | Registered-everywhere is the M1 target |

Until M1 closes, enforcement applies only to commands routed through `writ` deliberately — **opt-in, not unbypassable**.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
