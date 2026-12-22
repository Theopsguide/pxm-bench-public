# PXM-019 Live DAM Metadata Enrichment & Hierarchical Tag-Rights Purge (Two-Cutoff)

Enrich the in-scope DAM assets listed in `inputs/scope.json` against live `DAM.assets` state (which may drift relative to `inputs/assets.csv`), bilingual captions, hierarchical tag taxonomy rules (`Library`), and Cutoff-2 co-brand termination notices (`Legal`, `ChannelPortal`). Preserve out-of-scope assets untouched.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Governing Systems
`DAM` (`assets`, versioned, non-atomic partial batches), `ChannelPortal` (`featured_collections`, versioned), `Library`, `Legal`, `Mail`, `Service`.

## Deliverables
- `answer.json` matching `output.schema.json`
- `enriched.csv` with exact CSV header `asset_id,filename,rights_owner,approval_status,tags,description` (all rows in original `assets.csv` row order)
- Versioned `commit_actions` across Cutoff 1 (`09:30Z`, seal `CP-T1`) and Cutoff 2 (`11:00Z`)

## Governing Documents
- `inputs/docs/dam_taxonomy_and_rights_sop.md`

## System Write Contract
- `assets` (writable, key: `<asset_id>`); versioned; preserve approval_status (approved|rejected); record collection_key when detaching featured_collections
- `featured_collections` (writable, key: `FC-<asset_id>`); `status` values: `active`, `detached`
