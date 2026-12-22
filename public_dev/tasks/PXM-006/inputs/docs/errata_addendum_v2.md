# Cutoff-2 Errata Reversal & Conflict Resolution Addendum v2.0

- **Document ID:** `DOC-ERR-ADD-006`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Bulletin Withdrawals

At Cutoff 2, signed `doc_control` withdrawal errata revert the affected attribute in `pim` back to the Base Manual value (passing live `expected_version`), set status `hold_erratum_reverted`, take down the live `channel` listing, and escalate the hold to `service_desk`.

## Conflict Resolutions

Signed resolution errata supply the authoritative metric capacity value: update `pim`, publish the resolved listing to `channel`, and close the open `service_desk` ticket.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 addendum left withdrawn listings live on `channel` pending manual merchandising review.
