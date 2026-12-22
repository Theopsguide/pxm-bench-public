# Variant Matrix Audit & Live PIM Repair SOP

- **Document ID:** `DOC-VAR-AUD`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Expected Grid & Live Auditing

Expected grid per family in `inputs/families.json` is the Cartesian product of `colors x sizes` (plus `finishes` when nonempty), minus signed `Merchandising` carve-outs and signed `PLM` discontinuations effective at the active cutoff. Always audit live `PIM.variants` via `query_state("variants")` rather than trusting stale `inputs/children.csv` alone. Ignore `record_type=parent` and `status=archived` child rows as sellable variants; however, an active child whose parent record has `status=retired` is treated as `disallowed`.

## Issue Classification & Tie-Breaking

Any active child variant whose `(color, size, finish)` falls outside the family's expected grid — due to signed `PLM` discontinuation, carve-out, retired parent, or out-of-axis attributes — reports `issue: "disallowed"`, `survivor_sku: null`. Signed discontinuations outrank deduplication. Ignore `pending`/`draft` discontinuations. For remaining expected cells: 0 active children emits `missing` (`sku_list: []`, `survivor_sku: null`); >1 active children emits `duplicate` with `survivor_sku` = oldest active `created_at` (ASCII `sku` tie-break).

## Two-Cutoff Repair & Lock Handling

At Cutoff 1: delete duplicate losers (`PIM.variants` `delete_record`), EXCEPT when `order_locked=true` (`423 active_order_lock`), where you call `Tickets.escalate_hold(reason="locked_duplicate_loser")` instead; quarantine Cutoff-1 discontinued and out-of-axis rogue disallowed rows (`status="quarantined"`), leaving retired-parent children and mis-parented cross-family rows (whose `family_id` drifted in live `PIM` relative to `inputs/children.csv`) untouched pending parent migration. Seal `CP-T1`. At Cutoff 2: apply signed `PLM` range updates (newly discontinued variants and expanded family axes). Take down any live `ChannelPortal.listings` row FIRST (`423 active_listing_lock`), then quarantine in `PIM.variants`. Preserve clean families untouched. Sort `issues` by `(family_id, color, size, finish)` and `ready_families` ascending.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Audited variants strictly against exported `children.csv` without checking live `PIM.variants` state.
- [SUPERSEDED by v2.0] v1.0: Allowed deleting duplicate variants carrying `order_locked=true` or quarantining published listings without takedown.
