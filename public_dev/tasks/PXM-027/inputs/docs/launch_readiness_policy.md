# Multi-Market Launch Readiness & Regulatory Gates

- **Document ID:** `DOC-MKT-REG`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-09-01T00:00:00Z`
- **Status:** `ACTIVE`

## Scope & Release Boundary

Evaluate strictly the launch requests listed in `inputs/scope.json` from the full `inputs/requests.csv` export (in-scope rows are buried past row 150). Compare ISO-8601 timestamps in UTC (respecting offsets on US DST fall-back day). Explicit boundary: `effective_release_utc <= launch_from_utc` qualifies; `effective_release_utc > launch_from_utc` emits `release_date`.

## Market Compliance Gates

`CA-QC` requires BOTH `fr-CA` and `en-CA`; `FR` requires `fr-FR` and `ce_mark=approved`; `JP` requires `ja-JP` and `pse_mark=approved`; `US-NY` and `US-LA` require `en-US`. Emit sorted blocker codes from `lifecycle`, `locale`, `compliance_mark`, `price`, `rights`, `release_date`. Ignore draft embargo memos.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Treated `effective_release_utc == launch_from_utc` as blocked and accepted `fr-CA` alone for `CA-QC`.
