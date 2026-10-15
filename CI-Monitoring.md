# CI Monitoring

> [!NOTE]
> The Python `ci_taxonomy.py` / `babysit.py` monitor was removed with the Python layer (#144). The **Class A/B/C taxonomy came back in Rust** (#183) as `writ ci classify` — see [CI Classification Taxonomy](CI-Classification-Taxonomy). Interactive PR monitoring still belongs to the installed companion `babysit-pr` skill — see [PR Babysitting Loop](PR-Babysitting-Loop).

## Repo CI (`.github/workflows/`)

| Workflow | What it runs |
|---|---|
| `rust.yml` | `cargo fmt --check` + clippy on pinned Rust **1.97.1**; `cargo llvm-cov --workspace` on Ubuntu (lcov → Codecov); `cargo test --workspace` on macOS and Windows for platform parity |
| `security.yml` | `cargo audit` (prebuilt binary) + CodeQL; push, PR, and weekly Monday 08:00 UTC |
| `actionlint.yml` | Lints the workflow files themselves |
| `release.yml` | Binary builds on `v*` tags + release publish — see [Binary Releases](Binary-Releases) |

Coverage has one owner: `cargo llvm-cov` in `rust.yml` (`.github/codecov.yml` configures the gate). Dependabot watches dependencies (`.github/dependabot.yml`).

## External analyzers (config in repo)

| Tool | Config |
|---|---|
| DeepSource | `.deepsource.toml` |
| Codacy | `.codacy.yml` |
| Qlty | `.qlty/qlty.toml` — deliberately does not re-run clippy/fmt/test, which native CI owns |
| CodeRabbit | `.coderabbit.yaml` (added in #214) |
| Qodana | **Removed** (#155); the leftover `qodana/` report directory was deleted in #194 |

In `writ ci classify` terms, Actions jobs are Class A, Codacy / DeepSource / Sonar / Code Climate are Class B, and CodeRabbit and other review bots are Class C.

## PR monitoring

There is no in-repo babysit runtime. The operator flow is:

1. Open or update the PR with `writ gh-safe pr create …`.
2. Classify checks: `gh pr checks <n> --json name,state,bucket,workflow,link | writ --json ci classify`.
3. Diagnose Class A failures with `writ gh-safe run view <id> --log-failed`; for a flake, at most one `writ gh-safe run rerun <id>`.
4. Record Class B/C residual codes in the handoff notes. Never push empty retrigger commits.
5. Hand interactive monitoring (review threads, repeated cycles) to the companion `babysit-pr` skill.

`writ watchlist check` / `check-all` give a read-only per-job view of PR state and checks — see [Active Job Watchlist](Active-Job-Watchlist).

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
