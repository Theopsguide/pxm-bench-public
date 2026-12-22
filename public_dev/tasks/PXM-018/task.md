# PXM-018 Global Cross-Family Channel Title Optimization (Two-Cutoff)

Build globally optimal, collision-free NFC-normalized channel titles for the in-scope SKUs listed in `inputs/scope.json` across the channels in `inputs/channels.csv` against pre-existing `live_titles` queried from `ChannelPortal`, then re-optimize at Cutoff 2 around promo-locked Cutoff-1 listings after signed repack and certificate-revocation updates.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Deliverables
- `answer.json` matching `output.schema.json`, containing `channel_scores`, `compact_collision_choices` (items `{"plan_key": "<sku>|OPT"}`), `titles`, and `completion_status`
- Versioned `commit_actions` on `channel` (seal checkpoint `CP-T1` at Cutoff 1)

## Governing Documents
- `inputs/docs/channel_title_spec.md`
- `inputs/docs/supplier_feed_conventions.md`

## System Write Contract
- `channel` (writable, key: `<sku>|<channel>`); `status` values: `ready`, `blocked_forbidden`, `blocked_length`, `blocked_ambiguous_title`; versioned; write title, length, score (blocked rows: title=null, length=0, score=0); preserve brand, family_id, channel
- `live_titles` (read-only, key: `<listing_id>`)
