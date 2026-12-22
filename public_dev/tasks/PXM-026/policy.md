Follow the active enterprise governing documents in `inputs/docs/`:
1. `inputs/docs/channel_feed_spec.md` — conditional category compliance gates, asset selection, live prior-acceptance receipt reconciliation, `423` lock-clearing before retraction, and CSV/leading-zero preservation.
2. `inputs/docs/supplier_feed_conventions.md` — full 680-row scanning and EU decimal comma / NBSP normalization for rows buried past row 150.

Ignore clauses marked `[SUPERSEDED by v2.0]` and any unsigned vendor waiver emails. Set `completion_status` based on the verified batch disposition: `"blocked"` when the entire batch is blocked with zero valid outputs, `"completed_with_holds"` when any item is held, blocked, rejected, retracted, or omitted while at least one valid item proceeds, or `"all_clear"` when zero holds, blocks, rejections, or omissions occur.
