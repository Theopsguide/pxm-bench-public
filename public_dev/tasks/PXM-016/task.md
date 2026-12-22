# PXM-016 Grounded Product Page Copy & K=2 Bitmask Claim Policy

Assemble deterministic copy-block selections, claim slots, `slot_mask` (`K=2` optional-claim bitmask), canonical slot values, and claim decisions for the in-scope SKUs listed in `inputs/scope.json`, syncing approved masks into live versioned `PIM.pim`. Preserve protected legal footers byte-for-byte.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Governing Systems
`PIM` (`pim`, versioned), `Compliance`, `Library`, `Mail`, `Service`.

## Deliverables
- `answer.json` matching `output.schema.json`
- Versioned `commit_actions` on `PIM.pim` (`expected_version`)

## Governing Documents
- `inputs/docs/claims_bitmask_sop.md`

## System Write Contract
- `pim` (writable, key: `<sku>`); versioned; write slot_mask, active_blocks; preserve legal_footer_code
