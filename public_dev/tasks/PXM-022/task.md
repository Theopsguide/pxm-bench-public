# PXM-022 Normalize Units, GTIN-14 Registry & Pack Hierarchy

Convert the full semicolon-delimited supplier export (`inputs/supplier.csv`) into a validated 3-tier GDSN hierarchy (`each`, `inner`, `master`), preserving leading-zero GTIN-14 identifiers, checking physical mass and cross-level GTIN uniqueness, leaving blocked tiers blank rather than zero, and syncing live versioned `PIM.gtin_registry` records.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Governing Systems
`PIM` (`gtin_registry`, versioned), `WMS`, `VendorPortal`, `Library`, `Mail`.

## Deliverables
- `answer.json` matching `output.schema.json`, with `blockers` sorted ascending by `(id, field, reason)`
- `normalized.csv` with exact CSV header `id,each_gtin,inner_gtin,master_gtin,each_net_g,inner_net_g,inner_gross_g,master_net_g,master_gross_g` in supplier row order
- Versioned `commit_actions` on `PIM.gtin_registry` (`expected_version`)

## Governing Documents
- `inputs/docs/gdsn_packaging_guide.md`
- `inputs/docs/supplier_feed_conventions.md`

## System Write Contract
- `gtin_registry` (writable, key: `<id>`); `status` values: `active`, `syndicated`, `normalized`, `held`
