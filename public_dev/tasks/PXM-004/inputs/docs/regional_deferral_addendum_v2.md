# Regional Rule Applicability Addendum v2.0

- **Document ID:** `DOC-REG-ADD-004`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Approved & Active Filter

Only rules with `status == approved`, region matching the batch origin scope (`US`/`CA`, `US/CA`, or `ALL`), and `effective_from_utc <= eval_utc` trigger violations.

## Deferred Regional Schedules

Ignore `draft`, `superseded`, and approved rules explicitly deferred for the batch's origin regions by signed `governance` deferral memos.

## Cutoff-2 Re-evaluation

At Cutoff 2, re-check open `renewal_docket` records in `compliance`. Signed executed renewals covering the cutoff timestamp with uninterrupted coverage clear the SKU from `pending_renewal_skus` and move its `exception_id` into `verified_exception_ids`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 draft applied `EU`-scoped dry-goods mass limits globally to `US`/`CA` origin shipments.
