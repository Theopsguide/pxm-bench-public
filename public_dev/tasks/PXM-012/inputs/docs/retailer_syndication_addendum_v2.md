# Scoped Withdrawal, Restoration & Auto-Swap Syndication Addendum v2.0

- **Document ID:** `DOC-RET-ADD-012`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Selective Suspensions

Regional and crop+retailer suspensions must withdraw only matching placements and CDN edges, leaving unaffected regions, retailers, and master assets active.

## Cutoff-3 Restorations & Contract Auto-Swap

At Cutoff 3, apply only countersigned restorations effective at or before the Cutoff-3 timestamp (`12:00Z`). Apply replacement creative auto-swap only for eligible retailer edges whose live `contracts` row enables `auto_swap_allowed`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 addendum revoked global master assets for single-region suspensions.
