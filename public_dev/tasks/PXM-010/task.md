# PXM-010 Classify 3-level nested bundles under Kleene 3-valued logic & optimize featured slots

Classify the 3-level nested bundles in `inputs/products.json` and `inputs/bom_bundles.json` across `inputs/taxonomy.json`, governing docs in `inputs/docs/`, live `pim` (`query_state`), `engineering` bench logs, and `taxonomy` rules across two cutoffs (`09:30Z`, `11:00Z`). Select the strictly optimal `ch_marketplace` featured bundle allocation.

## Deliverables

Seal `CP-T1` at Cutoff 1 (`stage_checkpoint`), then write `/submission/answer.json` with `completion_status`, `bundle_classifications`, and `featured_allocations`.

## System Write Contract

- `pim` (read-only; key format: `<sku>`; allowed `status` values: `active`)
- `channel` (writable; key format: `<sku>`; allowed `status` values: `assigned`, `featured`, `held`, `listed`; fields: `featured`, `leaf`, `sku`, `status`, `watt`)
- `service_desk` (writable; key format: `<sku>`; allowed `status` values: `escalated`; fields: `status`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
