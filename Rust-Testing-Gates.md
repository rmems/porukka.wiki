# Rust Testing Gates

Two levels of gates, from `AGENTS.md` and `README.md`:

1. **Runtime safety gates** — real-time validation of commands executed by agents, in `writ-core`: subcommand allowlisting, branch verification, path sandboxing.
2. **Contributor quality gates** — static and dynamic checks required for code to be merge-ready.

## Runtime safety gates

The core architecture revolves around `SafeGitCommand` and `SafeGhCommand`, which gatekeep all subprocess execution:

```text
Command received
  → subcommand allowlist? (no → SUBCOMMAND_NOT_ALLOWED)
  → merge operation? (yes → MERGE_BLOCKED)
  → bare force? (yes → BARE_FORCE_PUSH)
  → mutating? (no → execute)
  → expected branch matches? (no → BRANCH_MISMATCH)
  → path sandbox safe? (no → PATH_NOT_ALLOWED)
  → execute subprocess
```

Branch verification runs immediately before mutation to minimize TOCTOU risk. See [Safe Git Execution Policy](Safe-Git-Execution-Policy) and [Error Handling Matrix](Error-Handling-Matrix).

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
| `rust.yml` | **quality**: `cargo fmt --check` + clippy with `-D warnings` on Rust **1.97.1** (pinned, matching `rust-toolchain.toml`); **test (ubuntu-latest)** (required gate): `cargo llvm-cov --workspace` with lcov upload to Codecov; **test (macos-latest, windows-latest)** on PRs and pushes for platform parity |
| `security.yml` | `cargo audit` (prebuilt binary via install-action, not compiled from source) and CodeQL analysis (Rust); runs on push, PR, and weekly on Monday 08:00 UTC |
| `actionlint.yml` | Lints the workflow files themselves (#149) |
| `release.yml` | Builds the `writ` binary for 5 targets on `v*` tags and publishes GitHub releases — see [Binary Releases](Binary-Releases) |

Coverage has one owner: `cargo llvm-cov` in `rust.yml` reporting to Codecov. The Codecov gate was given a target it can actually fail (#148). A previous second coverage tool (tarpaulin-built cobertura artifact that nothing downloaded) was removed (#147) as the slowest job in CI.

### Static analysis

- **DeepSource**: Rust + secrets analyzers enabled (`.deepsource.toml`, #169).
- **Codacy** config (`.codacy.yml`) documents the org quality gate's false-positive classes (agent-linter on absolute deny-by-default rules, cyclomatic complexity on coordination surfaces).
- **Qodana removed** (2026-09-13, #155): Cloud membership expired and `qodana-rust` is Ultimate/EAP-only with no community Rust linter to downgrade to. The `qodana/` results directory is leftover report output, not an active gate.

### Workspace lints

```toml
[workspace.lints.rust]
unsafe_code = "deny"
```

`unsafe` Rust is forbidden workspace-wide. `unsafe_code = "deny"` is enforced at the compiler level.

### Targeted defense tests

- **Object-ID smuggling defense** (#153): unit tests prove identity comparisons cannot be fooled by smuggled object IDs — relevant to the expected-branch and exact-base checks.
- **Start-point ambiguity** (#173): unqualified refs existing under multiple Git DWIM namespaces fail closed.
- **Fork PR import** (#182): `refs/pull/<n>/head` materialized into `refs/writ/import` and bound to the expected object ID before any worktree mutation.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
