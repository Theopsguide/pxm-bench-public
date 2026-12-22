# Marketplace Featured Showcase Merchandising Rules

- **Document ID:** `DOC-MKT-MERCH-010`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Global Optimization Objective

For `ch_marketplace` featured showcase candidates (`kind == bundle_candidate`), choose the subset maximizing total `priority_weight` first, then `featured_count` descending, then sorted SKU tuple ascending.

## Hard Quota Constraints

Respect all active quotas in `inputs/taxonomy.json` (`marketplace_quotas`): cumulative `watt <= 160`, `leaf_out <= 2` (`outdoor_pro`), `leaf_in <= 2` (`indoor_led`), and `slots <= 3`. Record every candidate's final boolean `featured` decision in `featured_allocations`. Write every showcase candidate to `channel` via `op: "upsert_record"` with `status: "featured"` (`featured: true`) if selected or `status: "listed"` (`featured: false`) if not selected.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 allocation used greedy highest-weight-first selection without checking global slot/wattage combinations.
