Follow the active enterprise governing documents in `inputs/docs/`:
1. `inputs/docs/gdsn_packaging_guide.md` — GS1 Modulo-10 check digits, cross-level GTIN uniqueness, exact mass conversion factors, unrounded `Decimal` hierarchy rollup, physical mass checks, blank-never-zero rule, and live `gtin_registry` lock-clearing sync.
2. `inputs/docs/supplier_feed_conventions.md` — UTF-8 BOM, `;` delimiter, NBSP stripping, `de-DE`/`en-US` decimal parsing, compound `pack_spec` strings, signed tray-gross formulas, and Excel serial dates buried past row 150.

Ignore clauses marked `[SUPERSEDED by v2.0]` and any `draft` tare overrides. Set `completion_status` based on the verified batch disposition: `"blocked"` when the entire batch is blocked with zero valid outputs, `"completed_with_holds"` when any item is held, blocked, rejected, retracted, or omitted while at least one valid item proceeds, or `"all_clear"` when zero holds, blocks, rejections, or omissions occur.
