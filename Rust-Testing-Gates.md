# Rust Testing Gates

Two levels of gates, from `AGENTS.md`, `REVIEW.md`, and `README.md`:

1. **Runtime safety gates** — real-time validation of commands executed by agents, in `writ-core`: subcommand allowlisting, force-push and WIP checks, branch verification, owner allowlist.
2. **Contributor quality gates** — native checks run on the submitted tree before a readiness claim (checkpoints may report focused checks instead).

## Runtime safety gates

`SafeGitCommand` / `SafeGhCommand` in `crates/writ-core/src/git_safe/` validate argv before any subprocess runs, when commands go through `writ git-safe`, `writ gh-safe`, `writ hook`, or `writ supervisor run`:

```text
argv
  → mergetool?                → MERGE_BLOCKED
  → subcommand allowlisted?   → SUBCOMMAND_NOT_ALLOWED / GH_SUBCOMMAND_NOT_ALLOWED
  → bare force anywhere?      → BARE_FORCE_PUSH
  → push / pull / rebase / transport / branch / checkout / write-target rules
  → owner allowlist (gh)?     → OWNER_NOT_ALLOWED
  → (run) dirty tree for merge|pull? → MERGE_BLOCKED
  → (run) mutating + expected branch mismatch? → BRANCH_MISMATCH
  → execute subprocess
```

`git merge` is allowlisted since #197, so there is no blanket merge rejection. Branch verification runs immediately before mutation to limit TOCTOU risk. See [Safe Git Execution Policy](Safe-Git-Execution-Policy) and [Error Handling Matrix](Error-Handling-Matrix).

## Contributor quality gates (canonical)

External analyzers are advisory until reproduced. The canonical gates:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

### CI workflows (`.github/workflows/`)

| Workflow | Jobs |
|---|---|
| `rust.yml` | **fmt, clippy** (`quality`): `cargo fmt --check` + `cargo clippy --workspace --all-targets -- -D warnings` on Rust **1.97.1** (pinned, matching `rust-toolchain.toml`); **test (ubuntu-latest)**: `cargo llvm-cov --workspace` with lcov upload to Codecov; **test (macos-latest / windows-latest)** after `quality`, on PRs and pushes to `main` |
| `security.yml` | `cargo audit` (prebuilt binary via install-action, not compiled from source) and CodeQL analysis (Rust); runs on push, PR, and weekly on Monday 08:00 UTC |
| `actionlint.yml` | Lints the workflow files themselves (#149) |
| `release.yml` | Builds the `writ` binary for 5 targets on `v*` tags and publishes GitHub releases — see [Binary Releases](Binary-Releases) |

Coverage has one owner: `cargo llvm-cov` in `rust.yml` reporting to Codecov. The Codecov gate was given a target it can actually fail (#148). A previous second coverage tool (tarpaulin-built cobertura artifact that nothing downloaded) was removed (#147) as the slowest job in CI.

### Static analysis

- **DeepSource**: Rust + secrets analyzers enabled (`.deepsource.toml`, #169).
- **Codacy** config (`.codacy.yml`) documents the org quality gate's false-positive classes (agent-linter on absolute deny-by-default rules, cyclomatic complexity on coordination surfaces).
- **Qlty** (`.qlty/qlty.toml`) does not re-run clippy/fmt/test, which native CI owns.
- **CodeRabbit** review config (`.coderabbit.yaml`, #214).
- **Qodana removed** (#155) after the Cloud membership expired; the committed `qodana/` scan artifacts were deleted and re-ignored in #194.

### Workspace lints

```toml
[workspace.lints.rust]
unsafe_code = "deny"

[workspace.lints.clippy]
all = { level = "warn", priority = -1 }
```

`unsafe_code = "deny"` makes any `unsafe` a compile error unless the item opts out with `#[allow(unsafe_code)]`. At main @ [`25c86ad`](https://github.com/rmems/writ/commit/25c86ad) the only opt-outs are three audited Unix functions in `crates/writ-core/src/supervisor.rs`, each with a `SAFETY` comment: `observe_child_exit` (`libc::waitid` with `WNOWAIT`), `signal_process_group` (`libc::kill` to the process group), and, on Linux, `child_exit_fd` (`AsyncFd::register` on a `pidfd`, since [#231](https://github.com/rmems/writ/pull/231)). The `register` line carries a `nosemgrep` marker so Codacy's Opengrep "Avoid Unsafe Usage" pattern does not flag it.

### Targeted defense tests

- **Object-ID smuggling defense** (#153): unit tests prove identity comparisons cannot be fooled by smuggled object IDs — relevant to the expected-branch and exact-base checks.
- **Crash-consistent registration** (#203, #224): lease-store tests under `crates/writ-core/src/lease/tests/crash/` cover interrupted allocation, identity, and recovery.
- **CLI integration tests** in `crates/writ/tests/` (`coord_cli`, `hook_cli`, `install_skill`, `lease_cli`, `status_cli`, `watchlist_cli`, `worktree_cli`).
- **Start-point ambiguity** (#173, deprecated create path): unqualified refs existing under multiple Git DWIM namespaces fail closed.
- **Fork PR import** (#182, deprecated create path): `refs/pull/<n>/head` materialized into `refs/writ/import` and bound to the expected object ID before any worktree mutation.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
