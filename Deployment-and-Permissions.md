# Deployment & Permissions

## What deploys

Two pieces: the **binary** (helpers and coordination) and the **skill** (portable agent procedure). See [Setup and Installation](Setup-and-Installation) and [Skill Install (clone & symlink)](Skill-Install).

- **Binary:** build from a source clone (`cargo build --workspace`, `cargo install --path crates/writ`). The crates.io name `writ` belongs to an unrelated project. GitHub releases v0.1.0 / v0.2.0 shipped no binary assets; the release workflow was fixed afterwards (#151) — see [Binary Releases](Binary-Releases).
- **Skill:** optional; symlink the clone into an agent skill root so `<root>/writ/SKILL.md` resolves.
- **Hooks (opt-in):** `writ install` writes `PreToolUse` matchers for `Bash(git *)` and `Bash(gh *)` plus `SubagentStart` / `SubagentStop` into `.claude/settings.json`, preserving unrelated user hooks. It does **not** register `WorktreeCreate` / `WorktreeRemove`; `writ hook` handles those events as coordination-only if a host sends them. Shared settings stay unregistered pending the [#124](https://github.com/rmems/writ/issues/124) burn-in (#227). See [Hook Dispatcher (Phase 1)](Hook-Dispatcher-Phase-1).

## Permissions model

There is no RBAC system. `AGENTS.md` assigns remote authorization to GitHub and execution permissions to the harness; writ adds local integrity and repository-target checks when its helpers are used.

| Layer | Responsibility | Security role |
|---|---|---|
| **Agent skill (`SKILL.md`)** | Procedure for discovery, workers, issue → PR, attribution | Guidance; not a security boundary |
| **Companion `babysit-pr` skill** | Interactive PR monitoring to merge-ready | Guidance; not a security boundary |
| **Rust core (`writ-core`)** | Git/gh allowlists, force-push and WIP checks, branch binding, owner allowlist, lease/coord ownership | Enforced at the writ process boundary, only on paths that go through writ |
| **GitHub** | Repository rules, reviews, checks, merge permissions | Remote authority |

Writ is not a recursive shell sandbox: host scripts and opaque API payloads can act beyond argv inspection.

### Core rules enforced by writ helpers

- **Force pushes:** bare `git push --force` / `-f` → `BARE_FORCE_PUSH`; `--force-with-lease` is the only rewrite path. `+refspec`, `--mirror`, `--delete`, `--prune`, `--all` are rejected.
- **Local integration:** `git merge`, `cherry-pick`, `rebase` are allowed into the assigned branch; dirty-tree merge/pull → `MERGE_BLOCKED`; `mergetool` blocked.
- **Checkout changes via gh:** `gh pr checkout`, branch-deleting `pr merge` / `pr close`, `issue develop --checkout` → `MERGE_BLOCKED`.
- **Remote PR actions:** `gh pr merge`, `ready`, `update-branch` are admitted (#221); GitHub decides.
- **Owners:** explicit targets must be on the configured allowlist → `OWNER_NOT_ALLOWED`.

### Allowlisted git subcommands (`git_safe/mod.rs` @ `ce57005`)

```text
add branch checkout cherry-pick clean clone commit config diff fetch log
ls-files ls-remote merge merge-base mv pull push rebase remote reset restore
rev-parse rm show stash status switch tag
```

### Allowlisted gh subcommands (`git_safe/gh.rs` @ `ce57005`)

```text
api auth browse gist issue label pr release repo run secret ssh-key variable workflow
```

`gh run` is limited to `download`, `list`, `rerun`, `view`, `watch`. Full rules: [Safe Git Execution Policy](Safe-Git-Execution-Policy).

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
