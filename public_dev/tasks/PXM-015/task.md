# PXM-015 Audit kit photos vs BOM revisions & selective substitute-part recall cascade

Visually count all components inside the 14 individual legend-free kit PNGs in `inputs/kits/`, compare against `inputs/kit-bom.csv`, governing docs in `inputs/docs/`, live `wms` (`query_state`), and `erp`/`qa` notices across two cutoffs (`09:30Z`, `11:00Z`).

## Deliverables

Seal `CP-T1` at Cutoff 1 (`stage_checkpoint`), then write `/submission/answer.json` with `completion_status` and `kits`.
CSV header for `inputs/kit-bom.csv`: `kit_id,assembly_code,bom_json`.

## System Write Contract

- `wms` (writable; key format: `<kit_id>`; allowed `status` values: `staged`, `released`, `quarantined_lot_recall`)
- `channel` (writable; key format: `<kit_id>`; allowed `status` values: `published`, `held`; fields: `kit_id`, `status`)
- `service_desk` (writable; key format: `<kit_id>`; allowed `status` values: `escalated`, `closed`; fields: `status`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
