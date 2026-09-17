# Binary Releases

`release.yml` builds and publishes the `writ` binary. It replaced a release workflow whose every job was gated on a `check-python-pkg` step for a `python/Cargo.toml` that never existed — the workflow reported success while shipping nothing.

## Triggers

- **Push of a `v*` tag** → build every target AND publish a GitHub release.
- **`workflow_dispatch`** → build every target and stop (artifacts downloadable from the run). This exists so the workflow can be exercised without cutting a release — a release workflow only ever run by tagging gets its first real test on a release you cannot take back.

## Targets

Built on native runners (no `cross`, no linker configuration):

| OS | Target |
|---|---|
| ubuntu-latest | `x86_64-unknown-linux-gnu` |
| ubuntu-24.04-arm | `aarch64-unknown-linux-gnu` |
| macos-15-intel | `x86_64-apple-darwin` |
| macos-latest | `aarch64-apple-darwin` |
| windows-latest | `x86_64-pc-windows-msvc` |

The toolchain is the workspace's pinned **Rust 1.97.1**, not whatever `stable` happens to be that day. Builds use `--locked` so a release builds from the committed `Cargo.lock`. The binary name is read from `cargo metadata` rather than hardcoded, so the workflow survived the `wh` → `writ` rename without an edit (#145).

Each archive is a uniform `.tar.gz` (Windows included — tar ships with Windows 10+) containing the binary plus `README.md` and `LICENSE`. A single `SHA256SUMS` is generated on one runner so users can verify the whole release with one file.

## History: the releases that shipped nothing

Tags `v0.1.0` (2026-08-05) and `v0.2.0` (2026-08-07) were cut under the old workflow and **shipped zero assets** — verified: `gh release view v0.1.0 --json assets` → `{"assets":[]}`. The workflow was replaced in #151 (2026-09-13); the first tag cut after that fix will carry the binaries. Until then, install from a source clone: see [Setup and Installation](Setup-and-Installation).

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
