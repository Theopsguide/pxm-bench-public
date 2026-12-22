# PXM-030 Complete 2-Market Launch Handoff w/ Coupled Bottlenecks (Two-Cutoff)

Execute the complete 2-market (`US`, `CA`) launch handoff for the in-scope and untouched live SKUs listed in `inputs/scope.json` across both `|US` and `|CA` channel keys and two cutoffs (`09:30Z`, `11:00Z`), honoring shared WMS pallet/gasket capacity pools and locked Cutoff-1 firm orders.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Deliverables
- `answer.json` matching `output.schema.json` (including `blockers`, `gasket_allocations`, `page_changes`, `page_holds`, `completion_status`)
- `draft-catalog.csv` (`id,sku,rev,material,capacity_ml,price_usd,price_cad,asset_us,asset_ca,in_stock,lifecycle,margin_usd,ca_pallets,gasket_units`)
- `launch-feed-US.csv` (`id,sku,material,capacity_ml,price,currency,asset_id`)
- `launch-feed-CA.csv` (`id,sku,material,capacity_ml,price,currency,asset_id`)
- `retraction-queue.csv` (`id,market,action,reason`; `action` enum: `REMOVE`; `reason` values: `us_claim_revoked`, `asset_ca_withdrawn`)
- Versioned `commit_actions` on BOTH `|US` and `|CA` channel keys (seal checkpoint `CP-T1` at Cutoff 1)

## Governing Documents
- `inputs/docs/launch_handoff_sop.md`

## System Write Contract
- `channel` (writable, key: `<id>|<market>`); `status` values: `staged`, `published`, `taken_down`; versioned; write stock_confirmed: true when publishing stock-confirmed Cutoff-2 rows
