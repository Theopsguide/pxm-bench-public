# PXM-029 Directed Accessory Fitment Graph & Live Compatibility Sync (Two-Cutoff)

Validate directed accessory compatibility requests listed in `inputs/scope.json` from the full `inputs/requests.csv` export against live `PIM.relationships` state, signed `Engineering` ECO updates, mixed 2-hop supersession chains, exclusions, and Cutoff-2 thermal rating downgrades across two cutoffs (`09:30Z`, `11:00Z`).

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Governing Systems
`PLM`, `Engineering`, `PIM` (`relationships`, versioned), `ChannelPortal` (`accessory_bundles`, versioned), `Service`, `Mail`.

## Deliverables
- `answer.json` matching `output.schema.json`
- `relationships.csv` with exact CSV header `product_sku,accessory_sku,relationship_type` (approved `compatible_accessory` links only, in request order)
- Versioned `commit_actions` across Cutoff 1 (seal `CP-T1`) and Cutoff 2

## Governing Documents
- `inputs/docs/eco_change_control.md`
- `inputs/docs/engineering_fitment_sop.md`

## System Write Contract
- `accessory_bundles` (writable, key: `<bundle_id>`); `status` values: `active`, `taken_down`; versioned; record relationship_key linking bundle records to relationships
- `relationships` (writable, key: `<product_sku>|<accessory_sku>`); `status` values: `active`
