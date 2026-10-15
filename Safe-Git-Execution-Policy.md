# Safe Git Execution Policy

`writ git-safe` and `writ gh-safe` validate a `git` or `gh` argv in `writ-core` (`crates/writ-core/src/git_safe/`) **before** the subprocess runs. A violation prints `writ: policy violation [CODE]: …` to stderr and exits **2**. The same checks run inside `writ hook` (PreToolUse) and for direct `git`/`gh` children of `writ supervisor run`. They are local integrity checks, not a GitHub authorization layer: GitHub decides remote permissions.

> [!NOTE]
> `git_safe.rs` was split into a module tree (`git_safe/mod.rs`, `gh.rs`, `gh_options.rs`, `identity.rs`, `origin.rs`, `restricted.rs`). The old "never-merge gate" was retired: local `git merge` is admitted (#197) and remote `gh pr merge` / `ready` / `update-branch` are admitted for allowed owners (#221).

## Git subcommand allowlist

`ALLOWED_GIT_SUBCOMMANDS` in `git_safe/mod.rs`:

```text
add branch checkout cherry-pick clean clone commit config diff fetch log
ls-files ls-remote merge merge-base mv pull push rebase remote reset restore
rev-parse rm show stash status switch tag
```

Anything else is `SUBCOMMAND_NOT_ALLOWED`. `git mergetool` is rejected with `MERGE_BLOCKED` (it can run configured helpers).

## Git rejections

| Pattern | Code |
|---|---|
| Bare `--force` / `-f` on any subcommand | `BARE_FORCE_PUSH` |
| `push` with a short cluster containing `f` (e.g. `-fu`), a `+src:dst` refspec, `--mirror`, `--delete`/`-d`/`:ref`, or `--prune` | `BARE_FORCE_PUSH` |
| `push --all` | `BRANCH_MISMATCH` |
| `pull` without `--ff-only` or an effective `--rebase` (last `--rebase`/`--no-rebase`/`--rebase=` wins, #223) | `MERGE_BLOCKED` |
| `rebase --exec` / `-x` | `SUBCOMMAND_NOT_ALLOWED` |
| `--receive-pack` / `--upload-pack` / `--exec` on push, pull, fetch, clone, ls-remote; `ext::` transport URLs | `SUBCOMMAND_NOT_ALLOWED` |
| `branch -m/-M/-c/-C` (rename/copy) | `BRANCH_MISMATCH` |
| `checkout`/`switch --detach`, or a smuggled detach/force letter in a short cluster (e.g. `checkout -fb`, `switch -fd`) (#223) | `BRANCH_MISMATCH` / `BARE_FORCE_PUSH` |
| `clone` destination or `--separate-git-dir` outside the working directory | `PATH_NOT_ALLOWED` |
| `clone -c`/`--config` assignment that carries a command value | `SUBCOMMAND_NOT_ALLOWED` |

## Execution-time checks (`SafeGitCommand::run`)

1. **Local merge admission** (`admit_local_merge`): `merge` and `pull` are refused when the working tree is dirty, so WIP is never clobbered. `--abort` / `--continue` / `--quit` recovery forms are allowed. Branch names do not decide authority.
2. **Expected branch**: for mutating subcommands (`add`, `branch`, `checkout`, `cherry-pick`, `clean`, `clone`, `commit`, `config`, `merge`, `mv`, `pull`, `push`, `rebase`, `remote`, `reset`, `restore`, `rm`, `stash`, `switch`, `tag`), a supplied `--expected-branch` must match the current branch (`BRANCH_MISMATCH`). The pin is **optional** for direct `git-safe`; omitting it proves nothing about assignment. Under `writ supervisor run` it is **required** for direct mutating git, and is checked last, right before spawn.
3. `git -C <repo> <args>` runs as a subprocess.

## gh rules

`ALLOWED_GH_SUBCOMMANDS` in `git_safe/gh.rs`:

```text
api auth browse gist issue label pr release repo run secret ssh-key variable workflow
```

| Rule | Code |
|---|---|
| Unlisted family | `GH_SUBCOMMAND_NOT_ALLOWED` |
| Local checkout changes: `pr checkout`, `pr merge`/`pr close` with local branch deletion, `issue develop --checkout`/`-c` | `MERGE_BLOCKED` |
| `gh run` verbs other than `view`, `list`, `watch`, `rerun`, `download` (so `run delete` / `run cancel` are blocked) | `GH_SUBCOMMAND_NOT_ALLOWED` |
| `run download --dir`/`-D` or `repo clone` destination outside the working directory | `PATH_NOT_ALLOWED` |
| `-R`/`--repo` (any pflag spelling), `GH_REPO`, `repo clone` targets, and literal owners in `gh api` paths (`repos/OWNER/…`, `orgs/OWNER/repos`, `users/OWNER/repos`, including `api.github.com` URLs) not in the owner allowlist | `OWNER_NOT_ALLOWED` |

Remote mutations such as `pr merge`, `pr ready`, `pr update-branch`, reviews, and `run rerun` are admitted for allowed owners; GitHub decides whether they succeed. See [Allowlist & Configuration](Allowlist-and-Configuration).

## Validation flow (git)

```text
argv
  → mergetool?                → MERGE_BLOCKED
  → subcommand allowlisted?   → SUBCOMMAND_NOT_ALLOWED
  → bare force anywhere?      → BARE_FORCE_PUSH
  → push / pull / rebase / transport / branch / checkout-switch / write-target rules
  → (run) dirty tree for merge|pull? → MERGE_BLOCKED
  → (run) mutating + expected branch mismatch? → BRANCH_MISMATCH
  → git -C <repo> …
```

See [Error Handling Matrix](Error-Handling-Matrix) for every `PolicyCode`.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
