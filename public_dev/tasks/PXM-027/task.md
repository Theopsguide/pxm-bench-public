# PXM-027 Multi-Depot Kit Allocation & Regulatory Launch Readiness (Three-Cutoff)

Assess the in-scope launch requests listed in `inputs/scope.json` across five regional markets AND solve the coupled multi-depot, five-component exact allocation optimization from `inputs/kit_components.csv` across three cutoffs (`09:30Z`, `11:00Z`, `12:30Z`) with irreversible locked firm orders and post-shock rebalancing.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Deliverables
- `answer.json` matching `output.schema.json` (regulatory readiness for all in-scope requests, plus `completion_status`)
- `handoff.json` matching `handoff.schema.json` with exact top-level keys `total_score`, `published_count`, and `allocations` (each item: `alloc_key` formatted `<request_id>|<depot>`, `request_id`, `depot`)
- Versioned `commit_actions` (seal checkpoint `CP-T1` at Cutoff 1 and `CP-T2` at Cutoff 2)

## Governing Documents
- `inputs/docs/depot_allocation_sop.md`
- `inputs/docs/launch_readiness_policy.md`
- `inputs/docs/supplier_feed_conventions.md`

## System Write Contract
- `channel` (writable, key: `<request_id>`); `status` values: `staged`, `published`, `taken_down`
- `depot_inventory` (read-only, key: `<depot>`)
