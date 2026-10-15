# Package JSON Contract

> [!NOTE]
> The repo has no `docs/json-contract.md`. The contract lives in `crates/writ-core/src/contract.rs` (generic envelope) and `crates/writ-core/src/status.rs` (status v2), with the compatibility matrix in `docs/cli-contract.md`. Full write-up: [V1 JSON Contract Protocol](V1-JSON-Contract-Protocol).

## Envelope

```json
{"ok":true,"schema_version":1,"command":"cli.bootstrap","data":{},"error":null}
```

| Field | Type | Description |
|---|---|---|
| `ok` | boolean | `true` for success, `false` for failure |
| `schema_version` | integer | `1` for the generic envelope; `2` for `cli.status` / `cli.jobs` and for selected exact-base `worktree.create` |
| `command` | string | Machine-readable command identifier |
| `data` | object | Command-specific payload |
| `error` | object \| null | Structured `{code, message}` on failure; `null` on success |

## Versioning

- `SCHEMA_VERSION = 1`, `EXACT_BASE_SCHEMA_VERSION = 2` (`contract.rs`); `STATUS_SCHEMA_VERSION = 2` (`status.rs`).
- Additive fields are compatible within a version; removals or semantic renames require a bump.
- Policy rejections from `git-safe` / `gh-safe` are stderr text with exit 2, not envelopes.

Captured response envelopes live in `docs/examples/`.

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
