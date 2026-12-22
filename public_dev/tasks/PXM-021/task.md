# PXM-021 Repair Product Variant Matrix & Live PIM Audit (Two-Cutoff)

Audit the heterogeneous product families (2D and 3D axes) listed in `inputs/scope.json` against live `PIM.variants` (which may diverge from `inputs/children.csv`), governing `PLM`/`Merchandising` notices, and Cutoff-2 range updates (`09:30Z`, `11:00Z`). Execute versioned repair commits while preserving clean families untouched.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Governing Systems
`PIM` (`variants`, versioned), `PLM`, `Merchandising`, `ChannelPortal` (`listings`, versioned), `Tickets` (`tickets`), `Mail`.

## Deliverables
- `answer.json` matching `output.schema.json`
- Versioned `commit_actions` across Cutoff 1 (seal `CP-T1`) and Cutoff 2

## Governing Documents
- `inputs/docs/variant_matrix_audit_sop.md`

## System Write Contract
- `listings` (writable, key: `<sku>`); `status` values: `published`, `taken_down`
- `tickets` (writable, key: `<sku>`); `status` values: `open`
- `variants` (writable, key: `<sku>`); `status` values: `active`, `quarantined`, `retired`
