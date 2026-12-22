# PXM-007 Normalize inherited marketing tags under market-divergent taxonomy DAG

Filter `inputs/pim.csv` (680 rows including archived baseline entries and near-collision SKU tokens) to the active review wave (`wave == Q4_REVIEW`), and normalize those 10 SKUs using `inputs/taxonomy_dag.json`, governing docs in `inputs/docs/`, live `pim` (`query_state`), `compliance` lab dossiers, and `legal` market bulletins across two cutoffs (`09:30Z`, `11:00Z`).

## Deliverables

Seal `CP-T1` at Cutoff 1 (`stage_checkpoint`), then write `/submission/answer.json` with `completion_status` and `results`.
CSV header for `inputs/pim.csv`: `sku,market,family_tags,base_tags,material_batch,resin_code,version,wave,last_reviewed_utc`.

## System Write Contract

- `pim` (writable; key format: `<sku>`; allowed `status` values: `normalized`, `hold`)
- `channel` (writable; key format: `<sku>`; allowed `status` values: `published`, `held`; fields: `approved_tags`, `sku`, `status`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
