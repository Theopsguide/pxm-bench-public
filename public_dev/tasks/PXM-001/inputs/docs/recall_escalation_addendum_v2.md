# Multi-Cutoff Recall Lock & Replacement Clearance Addendum v2.0

- **Document ID:** `DOC-RCL-ADD-001`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Cutoff-2 Locked Carrier Orders

Publishing at Cutoff 1 generates locked carrier orders in `orders`. At Cutoff 2, query `orders` and include exact `locked_order_ids` in every recall escalation ticket (`service_desk.escalate_hold`).

## Cutoff-3 Replacement Clearance Matching

At Cutoff 3, close pending replacement holds and republish only when carrier reweigh and active signed lab clearance match `(sublot_id, cert_revision)` and are effective by `12:00Z`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 addendum allowed clearing replacement sub-lots based on lab clearance alone without matching carrier reweigh `cert_revision`.
