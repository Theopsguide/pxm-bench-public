# PXM-023 Map Legacy PIM Export to Import (Two-Cutoff)

Map the in-scope legacy PIM records listed in `inputs/scope.json` from the full `inputs/legacy.json` export into an import delta across two cutoffs (`09:30Z`, `11:00Z`), reconciling live `PIM.pim` versions, preserving `null` clears vs omitted keys vs `0`, honoring `locked_fields`, resolving Kahn topological import order, and blocking deferred, cyclic, or unknown-vocabulary records.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Governing Systems
`PIM` (`pim`, versioned), `Governance`, `Library`, `Mail`, `Service`, `Tickets`.

## Deliverables
- `answer.json` matching `output.schema.json`
- `changes.csv` with exact CSV header `id,field,old,new,source`
- Versioned `commit_actions` on `PIM.pim` (`expected_version`) across Cutoff 1 (seal `CP-T1`) and Cutoff 2

## Governing Documents
- `inputs/docs/legacy_pim_migration_sop.md`
- `inputs/docs/supplier_feed_conventions.md`

## System Write Contract
- `pim` (writable, key: `<id>`); `status` values: `staged`; versioned; record import_batch on staged imports
