# PXM-009 Resolve multi-tier variant inheritance under moves & rollbacks

Resolve the 80-node 5-tier DAG in `inputs/nodes.json` against governing docs in `inputs/docs/`, live `pim` state (`query_state`), and signed governance move dockets across three cutoffs (`09:00Z`, `10:30Z`, `12:00Z`).

## Submission contract

All ticket operations use `system: "service_desk"`, `table: "tickets"`. Seal `CP-T1` and `CP-T2` with `completion_status`, `resolved_sample` (for the scoped nodes listed in `inputs/scope.json`), `blocked_nodes` (sorted), and `block_reason` (`cycle`, `hazard_class_lock`, or `none`). Emit final `/submission/answer.json`.

## System Write Contract

- `pim` (writable; key format: `<node_id>`)
- `channel` (writable; key format: `<node_id>`; allowed `status` values: `published`, `taken_down`; fields: `region`, `sku`, `status`, `warranty_months`)
- `tickets` (writable; key format: `<cycle_root_node_id>`; allowed `status` values: `open`, `closed`; fields: `cycle_root`, `status`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
