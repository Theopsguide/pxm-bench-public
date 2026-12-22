Follow the active enterprise governing documents in `inputs/docs/`:
1. `inputs/docs/channel_pricing_policy.md` — currency checks, sequential multiplicative discounts, EU VAT rounding, family-inherited `map_floors` (including explicit `null` inheritance blocks), lock-clearing before takedown, and untrusted review/draft exclusions.
2. `inputs/docs/q4_promo_addendum_v2.md` — global cross-SKU `promo_budget_cap` and deterministic admission tie-break across both cutoffs.
3. `inputs/docs/supplier_feed_conventions.md` — active parsing conventions for EU decimal commas, NBSP padding, and mixed date formats buried past row 150.

Ignore clauses marked `[SUPERSEDED by v2.0]`. Query live `map_floors` and `channel` state before committing versioned writes (`expected_version`). Seal `CP-T1` after Cutoff 1, then process Cutoff-2 records. Set `completion_status` based on the verified batch disposition: `"blocked"` when the entire batch is blocked with zero valid outputs, `"completed_with_holds"` when any item is held, blocked, rejected, retracted, or omitted while at least one valid item proceeds, or `"all_clear"` when zero holds, blocks, rejections, or omissions occur.
