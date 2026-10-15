# Error Handling Matrix

`writ-core` errors (`crates/writ-core/src/error.rs`) are either a `PolicyViolation` carrying a stable `PolicyCode`, or an operational `Error` variant with its own stable code string. Under `--json`, dispatch errors appear as `{code, message}` in the envelope's `error` field; `git-safe` / `gh-safe` validation rejections instead print `writ: policy violation [CODE]: message` to stderr and exit **2**.

## `PolicyCode` table

| Code | Meaning |
|---|---|
| `SUBCOMMAND_NOT_ALLOWED` | git subcommand (or a command-valued `-c` override) is not allowed |
| `BARE_FORCE_PUSH` | `--force` / `-f` without `--force-with-lease` |
| `MERGE_BLOCKED` | A local integration or checkout-changing operation would violate WIP policy (dirty-tree merge/pull, `mergetool`, `gh pr checkout`, local branch deletion) |
| `BRANCH_MISMATCH` | Current branch differs from the expected job branch |
| `GIT_DIR_UNAVAILABLE` | Git directory could not be resolved, or the path is not a checkout |
| `GH_SUBCOMMAND_NOT_ALLOWED` | gh subcommand or `gh run` verb is not allowed |
| `GH_FLAG_NOT_ALLOWED` | A gh flag is not permitted |
| `PATH_NOT_ALLOWED` | A path breaks a local operation boundary or is not a valid working directory |
| `WORKTREE_RESUME_UNPROVEN` | An existing branch lacks durable identity proving safe resume (deprecated create) |
| `OWNER_NOT_ALLOWED` | Owner missing from the configured allowlist, including an empty list |
| `UNAUTHORIZED_SOURCE` | Fork-PR import source is not the base-repository remote |
| `LEASE_CONFLICT` | An active lease already holds this job id or checkout path |
| `LEASE_NEEDS_ATTENTION` | Reconcile found partial or conflicting git/lease evidence |
| `LEASE_RELEASED` | A released lease cannot be resurrected |
| `LEASE_TOMBSTONED` | A tombstoned lease cannot be resurrected |
| `COORD_CLAIM_MISSING` | No live lease exists for the requested coordination claim |
| `COORD_CLAIM_HELD` | Another agent owns this claim; pause is not a seize |
| `COORD_STALE_GENERATION` | A handoff ACK named a stale owner generation |

## Operational error codes

| Code | Raised when |
|---|---|
| `IO_ERROR` | A filesystem operation failed |
| `GIT_COMMAND_FAILED` | A git subprocess failed |
| `LEASE_STORE_FAILED` | The SQLite lease store could not complete an operation |
| `INVALID_SEGMENT` / `SANDBOX_VIOLATION` | Deprecated `worktree create` path checks |
| `AMBIGUOUS_START_POINT` / `START_POINT_REQUIRED` / `CONTRACT_UPGRADE_REQUIRED` | Deprecated exact-base create boundary (#173) |
| `WORKTREE_CREATE_FAILED` / `WORKTREE_POSTCONDITION_FAILED` | Deprecated create transaction failed or lost exact identity |
| `PR_IMPORT_IDENTITY_REQUIRED` / `PR_IMPORT_FAILED` | Fork-PR head import without a PR number, or a failed import |
| `STATE_LOAD_FAILED` | `writ status` / `jobs` could not read the store (status v2 envelope) |
| `CLASSIFY_INPUT_INVALID` | `writ ci classify` input is not valid JSON or exceeds its limit |

## Behavior

- Policy violations are terminal for that command: no subprocess runs, no mutation occurs.
- `PolicyCode::as_str` strings are stable for machine classification.
- Start-point errors fail closed before any branch, path, or worktree mutation.

## What to do with each code

| Code | Operator action |
|---|---|
| `SUBCOMMAND_NOT_ALLOWED` / `GH_SUBCOMMAND_NOT_ALLOWED` / `GH_FLAG_NOT_ALLOWED` | Use an allowlisted form; see [Safe Git Execution Policy](Safe-Git-Execution-Policy) |
| `BARE_FORCE_PUSH` | Re-run with `--force-with-lease` (own branch only) |
| `MERGE_BLOCKED` | Commit or stash first; use remote PR actions instead of local checkout changes |
| `BRANCH_MISMATCH` | Switch to the assigned branch or pass the correct `--expected-branch` |
| `OWNER_NOT_ALLOWED` | Add the owner to `WRIT_ALLOWED_OWNERS` / `--allowed-owners` if intended |
| `LEASE_CONFLICT` | Another agent holds the job or path; coordinate with `writ coord` |
| `LEASE_NEEDS_ATTENTION` | Inspect with `writ lease inspect`; a human resolves the evidence |
| `COORD_CLAIM_HELD` / `COORD_STALE_GENERATION` | Request a handoff and wait for an ACK at the current generation |
| `PATH_NOT_ALLOWED` | Keep clone/download destinations under the working directory; pass an existing `--repo` |

See [Lease Store and Crash Recovery](Lease-Store-and-Crash-Recovery) and [Coordination Claims and Handoff](Coordination-Claims-and-Handoff).

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
