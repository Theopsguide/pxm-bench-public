# PXM-017 Localize Product Metadata for French Canada

Produce structured localization actions, canonical `fr-CA` glossary/unit strings, and review statuses for the in-scope SKUs listed in `inputs/scope.json`, syncing updated statuses and normalized capacities into versioned `PIM.pim`. Preserve untouched approved rows verbatim.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Governing Systems
`PIM` (`pim`, versioned), `TMS`, `Localization`, `Library`, `Mail`.

## Deliverables
- `answer.json` matching `output.schema.json`
- Versioned `commit_actions` on `PIM.pim` for modified SKUs only

## Governing Documents
- `inputs/docs/fr_ca_localization_guide.md`

## System Write Contract
- `pim` (writable, key: `<sku>`); versioned; write fr_status (approved|needs_review|blocked_missing_term), normalized_capacity
