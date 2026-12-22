# PXM-025 Non-Atomic Partial Import Recovery & 3-Wave Clawback (Three-Cutoff)

Reconcile the in-scope import requests listed in `inputs/scope.json` feeding nested storefront links in `inputs/links.json` across three cutoffs (`09:30Z`, `11:00Z`, `12:30Z`), reconciling live `PIM` drift, signed settlement reissue chains, coupled parent-receipt reversals, and reverse-topological Cutoff-3 clawback takedowns.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Deliverables
- `answer.json`, `retry.csv` with exact CSV header `id,sku,account,old_title,new_title,expected_version`, plus versioned `commit_actions` (seal checkpoint `CP-T1` at Cutoff 1 and `CP-T2` at Cutoff 2)

## Governing Documents
- `inputs/docs/import_recovery_sop.md`

## System Write Contract
- `channel` (writable, key: `<link_name>`); `status` values: `staged`, `published`, `taken_down`; versioned; record dependent_link on linked channel rows
- `imports` (writable, key: `<request_id>`); `status` values: `received`, `retried`
- `pim` (read-only, key: `<sku>`)
- `tickets` (writable, key: `<ticket_id>`); `status` values: `open`
