# Non-Atomic Import Recovery & Clawback Standard

- **Document ID:** `DOC-IMP-RCV`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-09-01T00:00:00Z`
- **Status:** `ACTIVE`

## Account Scope & Live Drift

Scope strictly to the `account` and `request_ids` listed in `inputs/scope.json`. Ignore out-of-scope account rows and preserve unrelated support tickets untouched. Always query live `pim` via `query_state("pim")` — local `current.csv` may be stale. Submit `Receiver` batches safely with `atomic: false` when partial recovery is needed; never double-retry an accepted row.

## Settlement Corrections & Arbitration

Follow reissue chains strictly within the active `account`, deduplicate identical ledger rows, apply only the highest signed reversal decision number, and cascade coupled parent-receipt reversals to child lines UNLESS a line's live PIM manual edit timestamp strictly postdates the arbitration UTC timestamp. Ignore wrong-account notices and informal rep waivers.

## Outcome Classification

`accepted` -> `confirmed` if `current == new` else `hold_state_mismatch`; `transient` -> `already_applied` if `current == new`, `retry` if `current == old` and `version == expected`, else `hold_conflict`; `validation` -> `hold_validation`; `pending` -> `wait`; voided settled receipt on clawback -> `hold_clawback`.

## Storefront Link DAG & Clawback Takedown

Per `inputs/links.json`, publish leaf links only when all members are `confirmed` or `already_applied`; publish composite links only when all child links are published. On Cutoff-3 clawback, take down dependent composite links BEFORE taking down affected child links (`423 active_dependent_link`) and escalate a `hold_clawback` ticket.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Submitted import retry batches with `atomic: true`, aborting valid rows on single-row drift.
- [SUPERSEDED by v2.0] v1.0: Allowed taking down leaf links prior to dependent composite links.
