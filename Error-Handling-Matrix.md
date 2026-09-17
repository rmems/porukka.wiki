# Error Handling Matrix

`writ-core` errors come in two families (`crates/writ-core/src/error.rs`): `PolicyViolation` (a hard stop at the enforcement boundary) and `Io` / operational errors. Policy rejections print `writ: policy violation [CODE]: message` to stderr and exit **2**.

## `PolicyCode` table

| Code | Meaning |
|---|---|
| `SUBCOMMAND_NOT_ALLOWED` | The git subcommand is not on the allowlist |
| `BARE_FORCE_PUSH` | Bare `--force` or `-f` was used without `--force-with-lease` |
| `MERGE_BLOCKED` | A merge subcommand or `gh pr merge` was attempted |
| `BRANCH_MISMATCH` | The current branch does not match the expected job branch |
| `GIT_DIR_UNAVAILABLE` | The git directory could not be resolved |
| `GH_SUBCOMMAND_NOT_ALLOWED` | The gh subcommand is not on the allowlist |
| `GH_FLAG_NOT_ALLOWED` | A gh subcommand flag is not permitted |
| `PATH_NOT_ALLOWED` | A path is outside the allowed sandbox (e.g. supervised `--repo`) |
| `WORKTREE_RESUME_UNPROVEN` | An existing worktree branch lacks a durable identity proving safe resume ownership |
| `UNAUTHORIZED_SOURCE` | The import source is not the configured base-repository remote (`origin`) |

## Behavior

- **Policy violations** are terminal for the command: no subprocess runs, no mutation occurs. They are printed to stderr and are **not** wrapped in a JSON envelope (unlike `--json` command errors, which carry `{code, message}` in the envelope's `error` field).
- **String representations** (`PolicyCode::as_str`) are stable for machine classification in JSON error envelopes.
- **Start-point errors** (`Error::StartPointRequired`) fail closed before any branch, path, or worktree mutation — e.g. ambiguous unqualified refs (#173) or a missing hook-supplied start ref.

## What to do with each code

| Code | Operator action |
|---|---|
| `SUBCOMMAND_NOT_ALLOWED` / `GH_SUBCOMMAND_NOT_ALLOWED` / `GH_FLAG_NOT_ALLOWED` | Use an allowlisted subcommand; check [Safe Git Execution Policy](Safe-Git-Execution-Policy) |
| `BARE_FORCE_PUSH` | Re-run with `--force-with-lease` (own branch only) |
| `MERGE_BLOCKED` | Never merge through the runtime; see the [one-shot merge protocol](Absolute-Safety-Guardrails#human-authorized-one-shot-merge-protocol) |
| `BRANCH_MISMATCH` | Verify the branch and pass the correct `--expected-branch` |
| `WORKTREE_RESUME_UNPROVEN` | Prove the branch's verified-base identity before resuming |
| `UNAUTHORIZED_SOURCE` | Use `--source-remote origin` |
| `PATH_NOT_ALLOWED` | Keep paths inside the sandboxed worktree root |

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
