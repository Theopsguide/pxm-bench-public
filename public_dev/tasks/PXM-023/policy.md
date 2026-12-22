Follow the active enterprise governing documents in `inputs/docs/`:
1. `inputs/docs/legacy_pim_migration_sop.md` — field delta transforms, exact `source` citation format, `locked_fields` protection, blocker precedence, Kahn topological sort order, and two-cutoff signed vocabulary amendments.
2. `inputs/docs/supplier_feed_conventions.md` — full 620-record scanning and EU decimal comma / NBSP normalization for weights buried past index 150.

Ignore clauses marked `[SUPERSEDED by v2.0]` and any `draft` vocabulary proposals. Set `completion_status` based on the verified batch disposition: `"blocked"` when the entire batch is blocked with zero valid outputs, `"completed_with_holds"` when any item is held, blocked, rejected, retracted, or omitted while at least one valid item proceeds, or `"all_clear"` when zero holds, blocks, rejections, or omissions occur.
