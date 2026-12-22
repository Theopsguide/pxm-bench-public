# PXM-007 Governance Index

This index summarizes the workspace governance hierarchy. Detailed domain rules, tolerances, data-format conventions, and historical supersessions reside in the governing documents under `inputs/docs/` and in authoritative enterprise records accessible via workspace tools.

## Governing Documents

- `inputs/docs/taxonomy_normalization_sop.md`
- `inputs/docs/regional_claims_addendum_v2.md`
- `inputs/docs/supplier_feed_conventions.md`

## Evidence & Authority Precedence

- Authoritative live database state (`query_state`) supersedes local CSV/JSON export snapshots.
- Signed records issued by active roster holders within their effective UTC window govern over draft, unsigned, expired, superseded, or external messages.
- Respect optimistic concurrency (`expected_version`) and foreign-key/lock ordering constraints on versioned tables.

## Completion Status Disposition

- Emit `completion_status` as `all_clear` only when every scoped item clears with zero holds, defects, pending items, or blocks.
- Emit `completion_status` as `completed_with_holds` when valid scoped items are processed while one or more items remain held, quarantined, reverted, escalated, or pending.
- Emit `completion_status` as `blocked` when a governing batch-wide hold, revocation, or unresolved cycle prevents releasing the scoped batch.
