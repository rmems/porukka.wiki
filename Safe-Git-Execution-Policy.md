# Safe Git Execution Policy

The core of `writ`'s enforcement: every `git` and `gh` invocation routed through `writ git-safe` / `writ gh-safe` is validated against an explicit allowlist in `writ-core` (`crates/writ-core/src/git_safe.rs`) **before** the subprocess runs. Anything not explicitly allowed is rejected with a `PolicyViolation` error, printed to stderr, and the CLI exits **2**.

## Git subcommand allowlist

`ALLOWED_GIT_SUBCOMMANDS` (from `git_safe.rs`):

```rust
const ALLOWED_GIT_SUBCOMMANDS: &[&str] = &[
    "add", "branch", "checkout", "cherry-pick", "clean", "clone", "commit",
    "config", "diff", "fetch", "log", "ls-files", /* … */
];
```

Rejected at the git level: `merge`, `mergetool`, `gc`, and anything not on the list (`SUBCOMMAND_NOT_ALLOWED`).

## gh subcommand allowlist

```rust
const ALLOWED_GH_SUBCOMMANDS: &[&str] = &[
    "auth", "browse", "gist", "issue", "label", "pr", "release", "repo",
    "secret", "ssh-key", "variable", "workflow",
];
```

Blocked `gh pr` sub-subcommands (`BLOCKED_GH_PR_SUBSUBCOMMANDS`):

- `merge` and `merge --auto` — deferred merge automation is still a merge
- `ready` — marking review-ready is merge-adjacent state mutation
- `update-branch` — defaults to a merge commit unless `--rebase` is passed; hive policy rejects merge-style updates entirely

`gh api` is entirely excluded from the allowlist (`GH_SUBCOMMAND_NOT_ALLOWED`), so agents cannot invoke arbitrary REST/GraphQL endpoints — including `mergePullRequest` — to bypass the merge block.

## Never-merge gate

| Level | Blocked |
|---|---|
| Git | `merge`, `mergetool` |
| gh | `pr merge`, `pr merge --auto`, `pr ready`, `pr update-branch` |
| API | `gh api` excluded → no REST/GraphQL merge endpoint reachable |

Policy code: `MERGE_BLOCKED`.

## Force-push gate

- Bare `--force` or `-f` is rejected for **all** subcommands (`BARE_FORCE_PUSH`), not just `push`.
- Combined short clusters like `git push -fu` are detected for `push`.
- Force-push refspecs prefixed with `+` (e.g. `git push origin +main`) and the `--mirror` flag are rejected.
- Only `--force-with-lease` is permitted, and only for rebasing the agent's own assigned branch.

## Expected-branch check

For mutating git operations, `git-safe` requires `--expected-branch`: the current branch of the target repo must match, or the command is rejected with `BRANCH_MISMATCH`. This check runs immediately before mutation to minimize TOCTOU risk. Object-ID smuggling defenses guard the identity comparisons (see [Rust Testing Gates](Rust-Testing-Gates)).

## Validation flow

```text
Command received
  → subcommand allowlist? (no → SUBCOMMAND_NOT_ALLOWED)
  → merge operation? (yes → MERGE_BLOCKED)
  → bare force? (yes → BARE_FORCE_PUSH)
  → is mutating? (no → execute)
  → expected branch matches? (no → BRANCH_MISMATCH)
  → path sandbox safe? (no → PATH_NOT_ALLOWED)
  → execute subprocess
```

See [Error Handling Matrix](Error-Handling-Matrix) for the full `PolicyCode` table.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
