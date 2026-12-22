# PXM-001 Reconcile product weights, split-lot transfers & recall cascades

Reconcile the 36 scoped US/CA SKUs/kits in `inputs/lot_genealogy.csv` against stale `inputs/pim_snapshot.csv` (180 rows incl. 144 out-of-scope controls), `inputs/supplier_primary.csv`, `inputs/supplier_secondary.csv`, governing docs in `inputs/docs/`, live `pim` (`query_state`), and enterprise records across three cutoffs (`09:00Z`, `10:30Z`, `12:00Z`).

## Submission contract

Seal `CP-T1` at Cutoff 1 and `CP-T2` at Cutoff 2 (`stage_checkpoint`) with `completion_status`, `findings`, `recalled_skus`, and `cleared_replacements`. Emit final `/submission/answer.json` and `/submission/handoff.json` (containing `locked_order_ids`, `live_sibling_sl14_skus`, and `held_sl08_skus`).

## System Write Contract

- `pim` (writable; key format: `<sku>`; allowed `status` values: `active`)
- `channel` (writable; key format: `<sku>`; allowed `status` values: `published`, `recall_hold`; fields: `docket`, `has_locked_order`, `net_g`, `sku`, `status`, `sublot_id`)
- `service_desk` (writable; key format: `<sku>`; allowed `status` values: `open`, `escalated`, `closed`; fields: `docket`, `locked_order_ids`, `net_g`, `status`, `sublot_id`)
- `orders` (read-only; key format: `ORD-T1-<sku>`; allowed `status` values: `carrier_booked`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
