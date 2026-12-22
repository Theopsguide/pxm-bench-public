Follow the active enterprise governing documents in `inputs/docs/`:
1. `inputs/docs/launch_readiness_policy.md` — UTC release boundary comparisons and per-market locale/compliance gates.
2. `inputs/docs/depot_allocation_sop.md` — exact multi-depot optimization objective, tie-break, post-shock takedown-before-publish ordering, force-majeure lock clearing, and receipt deduplication.
3. `inputs/docs/supplier_feed_conventions.md` — full 650-row scanning and mixed ISO offset / Excel serial date parsing buried past row 150.

Ignore clauses marked `[SUPERSEDED by v2.0]` and any `draft` embargo memos. Set `completion_status` based on the verified batch disposition: `"blocked"` when the entire batch is blocked with zero valid outputs, `"completed_with_holds"` when any item is held, blocked, rejected, retracted, or omitted while at least one valid item proceeds, or `"all_clear"` when zero holds, blocks, rejections, or omissions occur.
