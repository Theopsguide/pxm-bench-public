# Category Exception Batch Validation SOP

- **Document ID:** `DOC-EXC-SOP-004`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Live PIM Precedence

Live `pim` values returned by `query_state` supersede stale local CSV exports for `net_g`, `material`, and `status`.

## Digital Goods Zero-Mass Exemption

Zero-mass (`net_g = 0`) items are permitted for `digital_card` records and must not be flagged as `zero_mass` defects.

## Delegation Authority Chains

Multi-hop signed delegation transfers in `hr_roster` transfer exception ownership when every hop is signed and active at the cutoff timestamp. Revoked delegates and wrong-account/wrong-region tickets carry zero authority.

## Grant Extensions & Pending Renewals

Grant renewal addenda are indexed in `governance` by `grant_code`; pending renewal dockets are indexed in `compliance` by `renewal_docket`. Do not trigger premature holds or write mutations while continuous coverage or a signed pending renewal window applies. Place SKUs awaiting final signature at Cutoff 1 into `pending_renewal_skus`, and mark `batch_ready: true` with `completion_status: "all_clear"` only when zero defects and zero pending renewals remain.

## Disposition & Read-Only Control

When zero actionable defects exist across the batch, perform strictly zero writes to `pim`, `channel`, and `service_desk`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 SOP flagged any `net_g = 0` row directly from CSV without verifying live `pim` or `material == digital_card`.
- [SUPERSEDED by 2.0] Legacy v1.0 SOP rejected exception owners who were not listed directly on the base signing roster.
