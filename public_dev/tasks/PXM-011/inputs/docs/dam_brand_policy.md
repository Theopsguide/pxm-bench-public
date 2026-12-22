# DAM Studio Panel Verification & Brand Alt-Text Policy

- **Document ID:** `DOC-DAM-BRD-011`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Visual Panel Verification

Visually inspect all 12 individual studio panel PNGs in `inputs/panels/` (rendered without captions or legends) to confirm vessel color and surface background match `inputs/placements.json`.

## Prohibited Legacy Alt-Text Claims

Check `brand` governance notices for banned alt-text templates. Reject any placement using a banned legacy claim template with `status: "rejected_legacy_claim"`, `alt_text: null`, open a `service_desk` case, and leave the asset unapproved in `dam`.

## Optimistic Concurrency & Cutoff-2 Revocation

Pass live `expected_version` from `dam` (`query_state`) when approving or revoking assets. At Cutoff 2, when a signed `dam` notice withdraws a live panel finish, take down its `channel` placement first before calling `dam.revoke_asset` (to satisfy active-slot lock ordering), and escalate the hold to `service_desk`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 workflow relied on captioned contact sheets containing vessel/surface text strings.
