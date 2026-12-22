# Two-Market Launch Handoff & Shared Bottleneck SOP

- **Document ID:** `DOC-LCH-HND`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-01T08:00:00Z`
- **Status:** `ACTIVE`

## Untouched Live Catalog & Enrichment

Untouched live SKUs listed in `inputs/scope.json` remain byte-identical in `draft-catalog.csv` and MUST NOT be retracted, resent, or modified on either `|US` or `|CA` channel keys. Fill blank `material` / `capacity_ml` on in-scope rows from exact `(sku, rev)` approved supplier rows (converting `L` to `ml`). Equal-authority approved conflicts emit `source_conflict` and stay blank. Reconcile `inputs/pages.csv` strictly against the POST-enrichment draft: `complete` captures emit `page_changes`, `incomplete` emit `page_holds`.

## Shared Capacity Pools & Exact Objective

Optimize in-scope `(id, market)` launches subject to the shared `CA` pallet and lid gasket capacity pools published in signed `WMS` records plus non-blocked locked firm orders. Strict total order: `(total_launched_listings DESC, total_launch_margin_usd DESC, us_listings_launched DESC, sorted_tuple_of_(id, market) ASC)`. Record US-market gasket-bearing launches in `gasket_allocations` (`alloc_key` formatted `<id>|US`).

## Two-Cutoff Adjustments

After sealing `CP-T1`, incorporate signed `WMS` stock confirmations (`stock_confirmed: true`), damaged-lot quarantines (execute takedowns before publishes in deficit), `Compliance` US claim revocations, and `DAM` CA asset withdrawals. Emit `REMOVE` actions in `retraction-queue.csv` (`us_claim_revoked`, `asset_ca_withdrawn`). Ignore drafts.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Allowed greedy launch admission by highest unit margin ignoring shared pallet and gasket lot pools.
- [SUPERSEDED by v2.0] v1.0: Reconciled `pages.csv` against the raw pre-enrichment catalog export.
