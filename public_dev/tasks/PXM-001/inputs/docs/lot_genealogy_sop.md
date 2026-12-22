# Lot Genealogy & Weight Reconciliation SOP

- **Document ID:** `DOC-LOT-SOP-001`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Live PIM & Tare Deduction

Live `pim` (`query_state`) holds authoritative `version` and `weight_g` values; always pass `expected_version` when updating versioned tables. Deduct the `wms` `pack_code` tare weight from primary supplier gross weight before comparing with secondary supplier net weight.

## Directed Recall Reachability

A SKU or assembled kit is recall-affected if and only if a directed path exists in `lot_genealogy.csv` from any active in-scope recalled raw lot or split sub-lot to that SKU.

## Authority & Source Conflicts

Only signed notices issued by active roster holders within the `US/CA` market scope and effective at or before the active cutoff govern. Two conflicting `tier_1` sources yield `source_conflict` and an open `service_desk` case.

## Replacement Sub-Lot Holds

Rows carrying replacement pack code `PK-RPL` denote pending replacement sub-lots awaiting Cutoff-3 carrier reweigh and signed lab clearance (`cert_revision`-matched). Hold them out of Cutoff-1 publication and include them in pending replacement holds until cleared at Cutoff 3.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 SOP compared gross primary weight directly against net secondary weight without deducting `pack_code` tare.
