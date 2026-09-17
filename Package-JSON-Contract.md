# Package JSON Contract

> [!NOTE]
> This page previously mirrored `docs/json-contract.md`, which no longer exists in the
> repo. The authoritative contract now lives in `crates/writ-core/src/contract.rs` and is
> documented at [V1 JSON Contract Protocol](V1-JSON-Contract-Protocol). This page
> summarizes it for the package mirror.

## Envelope

```json
{"ok":true,"schema_version":1,"command":"cli.bootstrap","data":{},"error":null}
```

| Field | Type | Description |
|---|---|---|
| `ok` | boolean | `true` for success, `false` for failure |
| `schema_version` | integer | Always `1` for this version |
| `command` | string | Machine-readable command identifier (e.g. `worktree.create`, `cli.bootstrap`) |
| `data` | object | Command-specific payload |
| `error` | object \| null | Structured `{code, message}` on failure; `null` on success |

## Versioning

- Schema version 1 covers the cross-language CLI envelope (`SCHEMA_VERSION = 1`).
- The exact-base worktree-create boundary has its own version (`EXACT_BASE_SCHEMA_VERSION = 2`); `writ worktree create` requires `--schema-version 2`.
- Standard output is machine-readable JSON when `--json` is selected; diagnostics belong on stderr. Additive fields are compatible within v1; removals or semantic renames require a schema-version change.

Captured response envelopes live in `docs/examples/`.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
