# PXM-014 Match multi-angle hero/detail product shots & handle syndication recalls

Match the 8 variants in `inputs/variants.csv` across the 16 uncaptioned studio PNGs in `inputs/panels/` (8 hero frames + 8 detail frames), governing docs in `inputs/docs/`, live `dam` (`query_state`), and withdrawal/clearance bulletins across two cutoffs (`09:30Z`, `11:00Z`).

## Deliverables

Seal `CP-T1` at Cutoff 1 (`stage_checkpoint`), then write `/submission/answer.json` with `completion_status` and `matches`.
CSV header for `inputs/variants.csv`: `variant_id,hero_panel,detail_panel,asset_guid,trait`.

## System Write Contract

- `dam` (writable; key format: `<variant_id>`; allowed `status` values: `pending`, `approved`, `revoked`; fields: `approved`, `eu_slot`, `us_slot`)
- `channel` (writable; key format: `<variant_id>-<US|EU>`; allowed `status` values: `published`, `held`; fields: `slot`, `status`, `variant_id`)
- `service_desk` (writable; key format: `<variant_id>`; allowed `status` values: `escalated`, `closed`; fields: `status`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
