# PXM-028 Select Campaign Assets Within Usage Rights & Placement Portfolio (Two-Cutoff)

Select one `main` and one `detail` asset per in-scope campaign SKU across two cutoffs (`09:30Z`, `11:00Z`), reconciling family-level grants, SKU exclusions, independent talent-release expiry, signed settlement riders, versioned proof-queue `commit_actions`, and exact optimal paid-social placement allocation from `inputs/placements.csv`.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Governing Systems
`Licensing` (`proofs`, versioned), `DAM`, `Service`, `Library`, `Mail`, `Tickets`, `Legal`.

## Deliverables
- `answer.json` matching `output.schema.json` (including `selections`, `rejected`, `campaign_placements`, and `completion_status`)
- Versioned `commit_actions` on `Licensing.proofs` across Cutoff 1 (seal `CP-T1`) and Cutoff 2

## Governing Documents
- `inputs/docs/campaign_rights_addendum_v2.md`
- `inputs/docs/master_dam_rights_agreement.md`

## System Write Contract
- `proofs` (writable, key: `<asset_id>`); `status` values: `approved`, `provisional`, `revoked`
