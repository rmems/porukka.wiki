# Deployment & Permissions

## What deploys

Two pieces: the **binary** (enforcement) and the **skill** (portable agent procedure). See [Setup and Installation](Setup-and-Installation) and [Skill Install (clone & symlink)](Skill-Install).

- **Binary:** build from a source clone (`cargo build --workspace`, `cargo install --path crates/writ`). The crates.io name `writ` is taken by an unrelated project (no crates.io package); GitHub releases v0.1.0/v0.2.0 shipped no binaries (fixed in #151 — see [Binary Releases](Binary-Releases)).
- **Skill:** symlink the clone into an agent skill root so `<root>/writ/SKILL.md` resolves.
- **Hooks (Phase 1):** `writ install` writes the hook block into `.claude/settings.json` so Claude Code admits `PreToolUse` (Bash `git`/`gh` only), `WorktreeCreate`, and `WorktreeRemove` through the Rust boundary. See [Hook Dispatcher (Phase 1)](Hook-Dispatcher-Phase-1).

## Permissions model

Permissions are not managed through a traditional RBAC system. Safety comes from layered enforcement:

| Layer | Responsibility | Security role |
|---|---|---|
| **Agent skill (`SKILL.md`)** | When to discover work, spawn workers, run the issue→PR pipeline | Portable guidance; not a security boundary |
| **Companion `babysit-pr` skill** | Interactive PR monitoring to merge-ready | Operator guidance; not a security boundary |
| **Rust core (`writ-core`)** | Path sandboxing, branch verification, CLI allowlisting, no-merge hard stops | Authoritative safety layer; hard enforcement at the process boundary |
| **Interactive host connector** | The only agent-side one-shot merge path, gated by the current human instruction and live preflight | Not exposed to workers or the unattended runtime |

### Core prohibitions (deny-by-default)

- **Merges:** `gh pr merge`, `gh pr merge --auto`, `git merge`, GraphQL `mergePullRequest`, REST `PUT /repos/.../merge` — never permitted through the runtime.
- **Force pushes:** bare `git push --force` / `-f` forbidden; `--force-with-lease` only, for rebasing the agent's own assigned branch.
- **API access:** `gh api` is excluded from the allowlist.
- **Worktree/branch isolation:** each job edits only its assigned branch and isolated worktree.

### Allowlisted git subcommands

```rust
const ALLOWED_GIT_SUBCOMMANDS: &[&str] = &[
    "add", "branch", "checkout", "cherry-pick", "clean", "clone", "commit",
    "config", "diff", "fetch", "log", "ls-files", "ls-remote", "merge-base",
    "mv", "pull", "push", "rebase", "remote", "reset", "restore", "rev-parse",
    "rm", "show", "stash", "status", "switch", "tag",
];
```

(The wiki previously printed this from an older revision; the list above is from `git_safe.rs` @ `a3d0d57`.)

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
