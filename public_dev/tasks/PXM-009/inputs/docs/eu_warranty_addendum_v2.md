# EU Regional Warranty Floor Addendum v2.0

- **Document ID:** `DOC-WAR-ADD-009`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## EU Minimum Warranty Floor

`EU`-region nodes require `warranty_months >= 24` unless `consumable_exemption` is `true`.

## Hazard-Class Lock Holds

Nodes carrying `hazard_class == "class_9_locked"` remain listed in `blocked_nodes` with `block_reason: "hazard_class_lock"` even after topology cycles are resolved.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 addendum exempted EU variants from the 24-month floor when inherited from a US parent.
