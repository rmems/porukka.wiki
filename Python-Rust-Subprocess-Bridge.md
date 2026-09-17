# Python-Rust Subprocess Bridge

> [!CAUTION]
> **RETIRED — historical only.** The Python/Rust subprocess bridge was **removed in
> v0.2.0** (#144) per [ADR 0001](ADR-0001-Rust-Only-V1-Runtime). Nothing on this page
> describes the current tree.

What it was: the `WhClient` in the removed Python package located the `wh` binary through `WRIT_BIN` or `PATH`, invoked it as a subprocess, and validated the versioned JSON responses (envelope schema v1) back into Python data structures. It was the cross-language boundary between the Python orchestrator and the Rust CLI.

Current reality: the CLI **is** the boundary. Agents and host tools invoke `writ` directly (or via the Phase 1 hook dispatcher, `writ hook`). See [V1 JSON Contract Protocol](V1-JSON-Contract-Protocol) and [Hook Dispatcher (Phase 1)](Hook-Dispatcher-Phase-1).

---

*Retired 2026-09-16 by KAI — the Python layer was removed in v0.2.0 (#144).*
