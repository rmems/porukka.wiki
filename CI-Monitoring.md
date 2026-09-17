# CI Monitoring

> [!NOTE]
> This page replaced the old "CI Monitoring & Taxonomy" page, which documented the
> Python `ci_taxonomy.py`/`babysit.py` system (CheckClasses A/B/C, PRState enums).
> That system was removed with the Python orchestration layer (#144). Interactive PR
> monitoring now belongs to the installed companion `babysit-pr` skill — see
> [PR Babysitting Loop](PR-Babysitting-Loop).

## Repo CI (`.github/workflows/`)

| Workflow | What it runs |
|---|---|
| `rust.yml` | `cargo fmt --check` + clippy `-D warnings` on pinned Rust **1.97.1**; `cargo llvm-cov --workspace` on Ubuntu (required gate, lcov → Codecov); `cargo test --workspace` on macOS + Windows for platform parity |
| `security.yml` | `cargo audit` (prebuilt binary) + CodeQL (Rust); push, PR, and weekly Monday 08:00 UTC |
| `actionlint.yml` | Lints the workflow files themselves (#149) |
| `release.yml` | 5-target binary builds on `v*` tags + GitHub release publish — see [Binary Releases](Binary-Releases) |

Coverage has one owner: `cargo llvm-cov` in `rust.yml`. The Codecov gate was given a target it can actually fail (#148). The repo also watches its pinned dependencies (#150) — a CI job notices when nothing was watching them.

## External analyzers

- **DeepSource**: Rust + secrets analyzers enabled (`.deepsource.toml`, #169).
- **Codacy**: configured (`.codacy.yml`) with documented false-positive exclusions for the org quality gate.
- **Qodana**: **removed** 2026-09-13 (#155) after the Cloud membership expired. `qodana-rust` is Ultimate/EAP-only with no community Rust linter to downgrade to; the `qodana/` directory in the repo is leftover report output, not an active gate.

## PR monitoring

There is no in-repo babysit runtime. The operator flow is: `writ gh-safe` to open/update the PR, then hand it to the installed companion `babysit-pr` skill for interactive monitoring (CI diagnosis, flaky retries, review threads) until it reports merge-ready. A human still merges.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
