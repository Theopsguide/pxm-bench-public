# Receiving Packaging Label Reconciliation & Scale-Drift SOP

- **Document ID:** `DOC-RCV-LBL-013`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Label Orientation & Visual Reading

Warehouse camera captures in `inputs/labels/` may arrive upright or rotated 90°/270° clockwise; inspect actual pixel content across orientations without relying on unverified mail drafts.

## Occlusion Handling

Keep any opaque/masked label field strictly `null` with lot status `unreadable` (never infer masked net weights from gross minus tare or masked GTINs from catalog exports).

## GTIN & Mass Verification Rules

Validate GS1 `MOD-10` check digits, shipping-header vs product-block GTIN-14, and master vs inner-pack GTIN-14 agreement (`gtin_mismatch`). Convert printed weights (`kg * 1000`, `oz * 28.3495`, `ROUND_HALF_UP`) to integer grams; validate `gross - tare == net` (`gross_tare_inconsistent`) and live `wms.cubiscan_net_g` within `+/- 2 g` inclusive (`weight_mismatch`). For `gtin_mismatch` lots, emit `gtin14: null` and `net_g: null` in `answer.json`; for `gross_tare_inconsistent` and `weight_mismatch` lots, retain the decoded printed `gtin14` and `net_g`. At Cutoff 1, release passing lots in `wms` via `upsert_record` and escalate every non-released held lot in `service_desk` via `escalate_hold` (`status: "escalated"`, `reason: "<status>"`).

## Cutoff-2 Scale Drift & Allocation Freeze

When a signed `qa` calibration drift recall affects a released lot, freeze all active outbound distribution-center rows in `allocations` via `upsert_record` (`status: "frozen"`) before setting the lot status to `quarantined_scale_drift` in `wms` via `upsert_record` (avoiding `423` active-allocation lock errors), and escalate the hold in `service_desk` via `escalate_hold`. When a signed QA retake clears a prior weight hold, release the lot in `wms` via `upsert_record` and close the `service_desk` case via `close_case`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 SOP estimated occluded net weights using `gross - tare`.
