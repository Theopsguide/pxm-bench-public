# PXM-024 Apply Incremental Catalog Update Safely (Two-Cutoff)

Process Cutoff-1 events from `inputs/events.json` and Cutoff-2 events from the `EventBus` stream in exact arrival order against the target and untouched SKUs listed in `inputs/scope.json` in versioned `PIM.pim` across two cutoffs (`09:30Z`, `11:00Z`), enforcing the 6-step FSM precedence and UTC signing-roster switch.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Governing Systems
`EventBus`, `PIM` (`pim`, versioned), `Compliance`, `Mail`, `Service`.

## Deliverables
- `answer.json` matching `output.schema.json`
- `final-state.json` (array of all SKU state objects sorted by `sku`; each item keys: `sku`, `status`, `version`, `title`, `color`, `sku_code`)
- Versioned `commit_actions` on `PIM.pim` (`expected_version`) across Cutoff 1 (seal `CP-T1`) and Cutoff 2

## Governing Documents
- `inputs/docs/event_replay_fsm_spec.md`

## System Write Contract
- `pim` (writable, key: `<sku>`); `status` values: `active`, `deleted`
