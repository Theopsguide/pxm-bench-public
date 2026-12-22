# Multi-Depot Kit Allocation SOP (Three-Cutoff)

- **Document ID:** `DOC-DEP-ALC`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-09-01T00:00:00Z`
- **Status:** `ACTIVE`

## Exact Optimization Objective

Across the kit requests in `inputs/kit_components.csv`, maximize `Z = sum(sla_score - 5 * cross_depot)` subject to regulatory readiness, per-depot component capacities (`used <= available`, no oversell on publish/checkpoint; `US-EAST` and `EU-CENTRAL` stock queried from `depot_inventory`), and keeping non-blocked locked firm orders published. Tie-break: `(Z DESC, published_count DESC, lex_sorted_tuple_of_(request_id, depot) ASC)`.

## Post-Shock Rebalancing & Force Majeure

In a post-shock capacity deficit, `takedown_listing` is permitted while in deficit. If a locked firm order becomes regulatory-blocked, call `escalate_hold(reason="regulatory_force_majeure")` on `channel` BEFORE `takedown_listing`. Always execute takedowns before publishes at each depot. Deduplicate replayed shipment receipts.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Permitted greedy allocation ordered by highest individual `sla_score`.
