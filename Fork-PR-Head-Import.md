# Fork PR Head Import

> [!IMPORTANT]
> Fork-PR head import is part of the **deprecated** managed lifecycle (`writ worktree create|remove|prune`, deprecated in #199 / RM-1711). The code (`crates/writ-core/src/pr_import.rs`) is still present and behaves as described below at `ce57005`, but new work should let the harness create the checkout and use `writ worktree register`. See [Rust Worktree Management](Rust-Worktree-Management).

`writ worktree create --pr-number <n>` imports and verifies the exact head of a pull request **before** any worktree mutation (#182). This is how an operator or agent safely starts work on a fork PR without trusting the fork's ref advertisement.

## What it does

1. Materialize `refs/pull/<n>/head` from `origin` into an isolated namespace: `refs/writ/import/{pid}-{seq}-{nanos}/pr-{n}/head`.
2. Peel the imported ref to a commit.
3. **Require equality with the expected full object ID** — the 40-hex head SHA the operator supplied — before any worktree mutation.

## Source-remote rules

- The named remote bound to the base repository **must be `origin`** (`--source-remote`, default `origin`). Anything else fails closed with `UNAUTHORIZED_SOURCE`.
- The fork's `owner/repo` identity may be recorded for attribution via `--head-repo`, but it is **never used as fetch or checkout authority** — the fetch goes to `origin` only.
- Remote names that smuggle shell or URL trickery (e.g. `--upload-pack=sh`, URLs) are rejected.

## Usage

```bash
writ --json worktree create --schema-version 2 \
  --repo /path/to/repo \
  --start-point <expected-head-sha> \
  --pr-number 42 \
  acme example-org job-42 hive/issue-42
```

The `--start-point` still carries the expected object ID; the import verifies the fetched head equals it. Ambiguous unqualified start-point refs fail closed independently of this path (#173).

## Why this exists

Fork PR heads live in the fork's namespace. Importing `refs/pull/<n>/head` through `origin` into a writ-owned ref namespace — and binding it to an expected object ID — means a job's start point cannot be swapped between "fetch the ref" and "create the worktree." The import namespace includes the process ID, a sequence, and nanoseconds so concurrent imports never collide.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
