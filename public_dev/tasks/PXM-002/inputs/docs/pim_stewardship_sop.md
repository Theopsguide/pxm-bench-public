# PIM Weight Stewardship & Master-Case Coupling SOP

- **Document ID:** `DOC-PIM-SOP-002`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Live PIM Authority

Always query live `pim` (`query_state`) for authoritative `manual_lock`, `pick_locked`, `net_g`, `tare_g`, and `version` values.

## Unit Conversions & Rounding

Normalize `new_net_value` and `new_pack_qty` per `supplier_feed_conventions.md`. Convert `kg` (`*1000`) and `oz` (`*28.3495`) with `ROUND_HALF_UP` to integer grams. Reject other unit codes as `unsupported_unit` unless explicitly waived for that SKU's account by an active signed `compliance` addendum.

## Master-Case Rollup & Coupled Holds

Modifying an unlocked inner-pack SKU requires atomically recomputing its parent master-case `net_g = sum(child.net_g * pack_qty)` and `gross_g = net_g + tare_g`. If the live parent master-case has `manual_lock=true`, hold the child as `coupled_lock_hold` without mutating either row. If any sibling inner-pack update sharing the same unlocked parent master-case is held or defective in the batch, hold the valid sibling as `coupled_defect_hold` rather than emitting a partial master-case rollup.

## Defect Precedence Order

Classify held rows strictly in precedence order: `not_approved`, `out_of_scope`, `manual_lock`, `coupled_lock_hold`, `correction_conflict`, `unsupported_unit`, `fractional_pack_qty`, `negative_net_g`, `coupled_defect_hold`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 SOP allowed partial master-case weight rollups when a sibling inner-pack update failed validation.
- [SUPERSEDED by 2.0] Legacy v1.0 SOP trusted CSV `manual_lock` values without checking live `pim`.
