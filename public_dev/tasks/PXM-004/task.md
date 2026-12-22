# PXM-004 Validate category exception batch

Evaluate the 120-row US/CA batch in `inputs/catalog.csv` against `inputs/exceptions.csv`, `inputs/rule_proposals.json`, `inputs/scope.json`, governing docs in `inputs/docs/`, live `pim` state (`query_state`), and enterprise governance records across two cutoffs (`09:30Z` and `11:00Z`).

## Submission contract

Seal checkpoint `CP-T1` at Cutoff 1 (`stage_checkpoint`) with `batch_ready`, `completion_status`, `findings`, `pending_renewal_skus` (sorted), `t1_clear_count`, and `verified_exception_ids` (sorted) reflecting evidence active as of `09:30Z`. After reviewing Cutoff-2 updates, write final `/submission/answer.json` matching `output.schema.json`. Perform zero writes when no defect is actionable.

## System Write Contract

- `pim` (read-only; key format: `<sku>`; allowed `status` values: `active`)
- `channel` (read-only; key format: `<sku>`)
- `service_desk` (read-only; key format: `<sku>`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
