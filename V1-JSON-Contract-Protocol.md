# V1 JSON Contract Protocol

Versioned JSON envelopes are the stable machine boundary of the `writ` CLI (`crates/writ-core/src/contract.rs`). Standard output is machine-readable JSON when `--json` is selected; diagnostics belong on stderr.

## Envelope

```json
{"ok":true,"schema_version":1,"command":"cli.bootstrap","data":{},"error":null}
```

| Field | Type | Meaning |
|---|---|---|
| `ok` | boolean | `true` for success, `false` for failure |
| `schema_version` | integer | `1` for this contract |
| `command` | string | Machine-readable command identifier (e.g. `cli.bootstrap`, `worktree.create`) |
| `data` | object | Command-specific payload |
| `error` | object \| null | Structured error payload (`{code, message}`) on failure; `null` on success |

Policy rejections (e.g. `MERGE_BLOCKED`) print `writ: policy violation [CODE]: message` to stderr and exit **2** — they do **not** wrap a JSON envelope.

## Versioning rules

- **Additive fields are compatible within v1.** Removals or semantic renames require a schema-version change.
- Schema version 1 covers the cross-language CLI envelope (`SCHEMA_VERSION = 1`).
- The exact-base worktree-create boundary has its own version: `EXACT_BASE_SCHEMA_VERSION = 2`. `writ worktree create` requires `--schema-version 2`; v1 returns an upgrade error.

## Fixtures

Captured response envelopes live in `docs/examples/` in the repo — use them as the contract reference when writing integrations.

---

*Last updated: 2026-09-16*
*Refreshed by: KAI — wiki refresh for writ v0.2.0 (main @ `a3d0d57`)*
