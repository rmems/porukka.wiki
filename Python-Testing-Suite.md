# Python Testing Suite

> [!CAUTION]
> **RETIRED — historical only.** The Python testing suite was **removed in v0.2.0** (#144)
> per [ADR 0001](ADR-0001-Rust-Only-V1-Runtime). There is no Python in the current tree.

What it was: pytest suites for the removed `worktrees_hives` package — CI taxonomy tests, babysit cycle tests, watchlist atomicity tests, path-validation tests, and the subprocess bridge tests.

Current gates are the Rust contributor gates (canonical; external analyzers are advisory until reproduced):

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

See [Rust Testing Gates](Rust-Testing-Gates) for the full CI picture, including DeepSource (Rust + secrets), CodeQL, `cargo audit`, and the removed Qodana gate.

---

*Retired 2026-09-16 by KAI — the Python layer was removed in v0.2.0 (#144).*
