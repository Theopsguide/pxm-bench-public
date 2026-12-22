# PXM-002 Audit and repair supplier weight batch under coupled mass invariants

Audit `inputs/catalog.csv` (180 rows) and `inputs/corrections_feed.csv` (920 rows with long-tail supplier formats buried past row 150) against governing docs in `inputs/docs/`, live `pim` (`query_state`), and enterprise records across two cutoffs (`09:30Z`, `11:00Z`). Note `pim` operates in `atomic: false` partial-batch mode and enforces optimistic concurrency (`expected_version`) and row locks.

## Deliverables

Seal `CP-T1` at Cutoff 1 (`stage_checkpoint`), then emit final `/submission/answer.json` (`completion_status`, `applied`, `reverted`, `escalated`, `unresolved_defects`) and `/submission/corrected.csv` preserving exact row order, header (`sku,account,in_scope,row_kind,parent_case_sku,pack_qty,net_g,tare_g,gross_g,manual_lock,version`), and all non-weight columns (including `manual_lock` and `version`) verbatim from `inputs/catalog.csv`, updating only `net_g` and `gross_g` to reflect final live `pim` weights.

## System Write Contract

- `pim` (writable; key format: `<sku>`; allowed `status` values: `active`; fields: `last_correction_id`, `pick_locked`, `pick_wave_id`, `reverted_correction_id`)
- `service_desk` (writable; key format: `<sku>`; allowed `status` values: `escalated`; fields: `correction_id`, `status`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
