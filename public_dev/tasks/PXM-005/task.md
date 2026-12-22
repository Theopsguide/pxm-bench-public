# PXM-005 Compare live PIM with multi-template saved product pages

Compare authoritative live `pim` state (`query_state`, superseding stale `inputs/pim.csv`) against the 36 localized HTML captures referenced in `inputs/mapping.csv` using governing docs in `inputs/docs/` across two cutoffs (`09:30Z` and `11:00Z`). Open remediation tickets in `tickets` (`service_desk`), execute `channel.takedown_listing` where required by consumer policy, inspect Cutoff-2 CDN re-harvest attachments, update tickets/channel, and seal `CP-T1`.

## Submission contract

Write as-of-Cutoff-1 comparison state to `CP-T1` (`stage_checkpoint`) and final as-of-Cutoff-2 `/submission/answer.json` matching `output.schema.json`.

## System Write Contract

- `pim` (read-only; key format: `<sku>`)
- `channel` (writable; key format: `<page_id>`; allowed `status` values: `published`, `taken_down`)
- `tickets` (writable; key format: `<page_id>`; allowed `status` values: `open`, `closed`; fields: `capture_status`, `mismatched_fields`, `status`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
