Follow the active enterprise governing documents in `inputs/docs/`:
1. `inputs/docs/channel_title_spec.md` — mandatory NFC core construction, statutory suffixes, prohibited terms, approved abbreviation penalties, closed-form scoring, pairwise uniqueness against `live_titles` and `promo_locked` rows, and two-cutoff re-optimization.
2. `inputs/docs/supplier_feed_conventions.md` — full 640-row scanning and NBSP trimming rules for rows buried past row 150.

Ignore clauses marked `[SUPERSEDED by v2.0]` and any `draft` abbreviation proposals. Set `completion_status` based on the verified batch disposition: `"blocked"` when the entire batch is blocked with zero valid outputs, `"completed_with_holds"` when any item is held, blocked, rejected, retracted, or omitted while at least one valid item proceeds, or `"all_clear"` when zero holds, blocks, rejections, or omissions occur.
