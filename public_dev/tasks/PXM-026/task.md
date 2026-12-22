# PXM-026 Prepare Validated Channel Feed

Evaluate the in-scope SKUs listed in `inputs/scope.json` from the full `inputs/products.csv` export across two coupled retail channels honoring conditional category compliance rules, live `ChannelPortal.channel` prior acceptance receipts, and signed evidence withdrawals.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Governing Systems
`ChannelPortal` (`channel`, versioned), `TradingPartners`, `Compliance`, `Mail`.

## Deliverables
- `answer.json` matching `output.schema.json`
- `harbor_feed.csv` with exact CSV header `id,sku,title,material,price,currency,image_path`
- `apex_feed.csv` with exact CSV header `id,sku,title,material,price,currency,image_path`
- `retraction_queue.csv` with exact CSV header `id,sku,channel,reason`
- Versioned `commit_actions` on `ChannelPortal.channel`

## Governing Documents
- `inputs/docs/channel_feed_spec.md`
- `inputs/docs/supplier_feed_conventions.md`

## System Write Contract
- `channel` (writable, key: `<id>`); `status` values: `accepted_harbor`, `published_harbor`, `retracted`
