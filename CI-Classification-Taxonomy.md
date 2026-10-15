# CI Classification Taxonomy

`writ ci classify` sorts each PR status check into **Class A / B / C** by *who owns the check*, so a worker fixes what it can fix, uses one official rerun for a flaky first-party job, and never pushes empty commits to wake a third-party bot. The taxonomy returned in #183 (`crates/writ-core/src/ci_taxonomy/`); the policy write-up is the repo's [`docs/ci-taxonomy.md`](https://github.com/rmems/writ/blob/main/docs/ci-taxonomy.md).

It is classification only: not a merge path, not auto-merge, and not a babysit loop.

## Usage

```bash
gh pr checks <n> --json name,state,bucket,workflow,link | writ --json ci classify
writ --json ci classify --file checks.json
```

Input is either `gh pr checks` JSON or a GraphQL `statusCheckRollup` payload (legacy aliases `conclusion`, `workflowName`, `detailsUrl` are accepted). The envelope command is `ci.classify`. Invalid JSON, a missing or unreadable file, or input over 4 MiB returns `ok: false` with `CLASSIFY_INPUT_INVALID`.

## How a check is classed

Rules are evaluated in this order (`classify.rs`):

| Order | Class | Matches |
|---|---|---|
| 1 | **B** — quality gate | Name text containing Codacy, Code Climate, DeepSource, or the word Sonar / SonarCloud / SonarQube; or a `codacy.com` link |
| 2 | **C** — third-party review | The words Kilo, Gitar, Dependabot, Renovate; CodeRabbit; any "code review" text; Copilot + review; or a `kilo.ai`, `coderabbit.ai`, `gitar.ai` link |
| 3 | **A** — first-party CI | A `github.com/…/actions/runs/…` link, a `dev.azure.com` / `visualstudio.com` link, or any non-empty workflow name |
| 4 | **C** | Everything else (unknown providers default to C) |

B and C name matches win over an Actions URL, so a Codacy CheckRun stays B.

## What each class allows

| Class | Allowed | Forbidden |
|---|---|---|
| A | Read logs (`writ gh-safe run view <id> --log-failed`); fix source on the assigned branch; **one** official `gh run rerun` for a flake (timed out, startup failure, or cancelled, with a run id) | Empty retrigger commits; rerun spam while pending |
| B | Fix concrete file-and-line findings; push and reply with the SHA | Empty pushes to wake the gate; rerunning a dashboard gate; looping on `ACTION_REQUIRED` with no in-repo finding |
| C | Record a residual; handle any inline review threads the bot left; keep fixing Class A in the same cycle | Empty retrigger commits; spending a fix budget on a gate the agent cannot close |

## Conclusions and requiredness

- Pending means wait and keep working. Skipped is non-blocking but is **not** a pass; a skip-only or empty rollup is `unknown`. `STALE` counts as a failure. `ACTION_REQUIRED` on a Class B gate is a residual human gate unless there are concrete findings.
- Class is separate from **requiredness**, which is read only from `isRequired` / `is_required` / `required` and never inferred from a vendor name. Observations are `required_failure`, `advisory_finding`, `pending`, `external_access`, `unknown_requiredness`, `success`, and `skipping`.
- `required_failure_count` counts only `required_failure`; `fixable_failure_count` counts only checks whose action is a source fix.

## Residual codes and collaboration view

Structured residual strings (for example `class_b:codacy_action_required`, `class_c:kilo_pending`, `class_c:coderabbit_pending`, `class_c:gitar_fail`, `class_c:third_party_fail`) go into handoff notes and watchlist blocker lists. Class C pending emits a residual; Class A/B pending does not.

`data.collaboration` is a derived copy of the rollup (`ci_class`, observation counts, `residual_codes`) with `blocks_unrelated_workers: false`, `continue_other_work` true unless a required check failed, and `forbid_empty_retrigger_commit: true`. Classifying writes nothing to the lease store or `watched.json`.

The job-level `ci_class` (`pass` / `fail` / `pending` / `unknown`) is a separate rollup, not A/B/C. See [CI Monitoring](CI-Monitoring) and [Active Job Watchlist](Active-Job-Watchlist).

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `ce57005`*
