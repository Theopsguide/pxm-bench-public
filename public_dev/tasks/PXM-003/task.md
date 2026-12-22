# PXM-003 Resolve duplicate product identities across transitive bridges & ASIN redirects

Resolve the product identity clusters across `inputs/catalog.csv` (720 rows including archived singletons and near-collision IDs past row 150) using stale `inputs/retail_links.csv`, governing docs in `inputs/docs/`, live `pim` and `channel` (`query_state`), and signed `mdm` crosswalk/audit records across two cutoffs (`09:30Z`, `11:00Z`).

## Deliverables

Seal `CP-T1` at Cutoff 1 (`stage_checkpoint`), then write `/submission/answer.json` with `completion_status`, `merges`, `splits`, `holds`, and `asin_redirects`.
CSV headers: `catalog.csv` has `record_id,gtin14,uom,vendor_item_no,created_utc,csv_status`; `retail_links.csv` has `asin,target_record_id,active`.

## System Write Contract

- `pim` (writable; key format: `<record_id>`; allowed `status` values: `active`, `merged`)
- `channel` (writable; key format: `<asin>`)
- `service_desk` (writable; key format: `<component_min_record_id>`; allowed `status` values: `escalated`; fields: `records`, `status`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
