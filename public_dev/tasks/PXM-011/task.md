# PXM-011 Verify studio media placements, alt text & Cutoff-2 finish revocations

Inspect the 12 uncaptioned studio panel PNGs in `inputs/panels/`, `inputs/placements.json`, `inputs/alt_templates.csv`, governing docs in `inputs/docs/`, live `dam` (`query_state`), and `brand`/`dam` notices across two cutoffs (`09:30Z`, `11:00Z`).

## Deliverables

Seal `CP-T1` at Cutoff 1 (`stage_checkpoint`), then write `/submission/answer.json` with `completion_status` and `placements`.
CSV header for `inputs/alt_templates.csv`: `template_id,pattern`.

## System Write Contract

- `dam` (writable; key format: `<panel_id>`; allowed `status` values: `pending`, `approved`, `revoked_finish`; fields: `approved`, `slot_ref`)
- `channel` (writable; key format: `<slot_id>`; allowed `status` values: `published`, `held`; fields: `panel_id`, `slot_id`, `status`)
- `service_desk` (writable; key format: `<slot_id>`; allowed `status` values: `open`, `escalated`; fields: `status`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
