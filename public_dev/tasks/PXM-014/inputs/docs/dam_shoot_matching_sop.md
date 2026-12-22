# Multi-Angle Hero & Detail Asset Matching SOP

- **Document ID:** `DOC-DAM-MATCH-014`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Visual Inspection Standard

Inspect every individual hero PNG (`inputs/panels/hero_*.png`) and detail PNG (`inputs/panels/detail_*.png`) directly from rendered pixels. Panels carry no captions or legends. Any detail frame obscured by an opaque hatch/corruption mask lacks sufficient visual evidence and must be classified as `hold_insufficient_evidence`.

## AssetGUID Governance Checks

Cross-check each variant's `asset_guid` against signed `dam` bulletins before approving. Active withdrawal bulletins require holding the variant as `hold_insufficient_evidence` and escalating to `service_desk`.

## Syndication & Lock Ordering

Approve valid `exact_match` variants in `dam` (passing live `expected_version`) and publish both `US_WEB` and `EU_APP` placements in `channel`. At Cutoff 2, when a signed color-profile recall withdraws a live variant, take down active `channel` placements first before invoking `dam.revoke_asset` to avoid active-placement lock conflicts (`423`). When a previously withdrawn variant receives signed reshoot clearance, approve it in `dam`, publish both placements, and close its `service_desk` hold ticket.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 workflow relied on text `WITHDRAWN` stamps overlaid on contact sheets.
