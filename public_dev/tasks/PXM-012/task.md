# PXM-012 Regional asset withdrawals, derivative crops & cached placements

Audit 18 master creatives (`inputs/creatives/`), 36 derivative crops (`inputs/derivatives.csv` + `inputs/crops/`), and 48 placements (`inputs/placements.csv`) using governing docs in `inputs/docs/` across 3 retailer CDN edges and 3 cutoffs (`09:00Z`, `10:30Z`, `12:00Z`).

## Submission contract

Seal `CP-T1` and `CP-T2` with `completion_status` and `decisions` (`slot_id`, `disposition`, `reason`). Emit final `/submission/answer.json` and `/submission/handoff.json` (`purged_edge_keys_t2`, `restored_slots_t3`, `auto_swapped_slots_t3`, `kept_live_mst02_slots`).

## System Write Contract

- `dam` (writable; key format: `<master_id>`; allowed `status` values: `pending`, `approved`, `revoked`)
- `channel` (writable; key format: `<slot_id>`; allowed `status` values: `published`, `withdrawn`; fields: `master_id`, `slot_id`, `status`)
- `cdn_cache` (writable; key format: `EDGE-<slot_id>`; allowed `status` values: `cached`, `purged`; fields: `edge_key`, `master_id`, `slot_id`, `status`)
- `contracts` (read-only; key format: `<retailer_id>`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
