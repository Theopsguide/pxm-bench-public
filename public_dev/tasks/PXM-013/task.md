# PXM-013 Reconcile paired master/inner packaging labels & scale-drift quarantine cascade

Inspect all 18 label PNGs in `inputs/labels/` (some rotated 90°/270° clockwise) referenced by `inputs/pim.csv` (12 incoming lots, 6 paired master+inner), governing docs in `inputs/docs/`, query live `wms` (`query_state`), and follow signed `qa` SOP/calibration bulletins across two cutoffs (`09:30Z`, `11:00Z`).

## Deliverables

Seal `CP-T1` at Cutoff 1 (`stage_checkpoint`), then write `/submission/answer.json` with `completion_status` and `lots`.
CSV header for `inputs/pim.csv`: `lot_code,qa_inspect_id,scale_id,paired,expected_gtin14,expected_net_g,master_label_file,inner_label_file`.

## System Write Contract

- `wms` (writable; key format: `<lot_code>`; allowed `status` values: `receiving`, `released`, `quarantined_scale_drift`; fields: `alloc_east`, `alloc_west`, `gtin14`, `net_g`)
- `allocations` (writable; key format: `ALLOC-<DC>-<lot_code>`; allowed `status` values: `frozen`; fields: `dc`, `lot_code`, `status`)
- `service_desk` (writable; key format: `<lot_code>`; allowed `status` values: `escalated`, `closed`; fields: `status`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
