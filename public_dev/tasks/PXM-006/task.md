# PXM-006 Enrich product specs from raster-scanned manuals, bulletins & Cutoff-2 errata

Reconcile the 20 SKUs in `inputs/pim.csv` against raster-scanned `inputs/base_manual.pdf`, `inputs/engineering_bulletins.pdf`, `inputs/errata_notices.pdf`, governing docs in `inputs/docs/`, live `pim` (`query_state`), and `doc_control` notices across two cutoffs (`09:30Z`, `11:00Z`).

## Deliverables

Seal `CP-T1` at Cutoff 1 (`stage_checkpoint`), then write `/submission/answer.json` with `completion_status` and `updates`.
CSV header for `inputs/pim.csv`: `sku,material,capacity_ml,locked,version`.

## System Write Contract

- `pim` (writable; key format: `<sku>`; allowed `status` values: `active`, `updated`, `hold_erratum_reverted`)
- `channel` (writable; key format: `<sku>`; allowed `status` values: `published`, `held`; fields: `capacity_ml`, `material`, `sku`, `status`)
- `service_desk` (writable; key format: `<sku>`; allowed `status` values: `open`, `escalated`, `closed`; fields: `status`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
