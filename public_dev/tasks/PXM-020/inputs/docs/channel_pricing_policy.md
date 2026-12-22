# Channel Pricing & MAP Floor Governance Policy

- **Document ID:** `DOC-PRC-POL`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-09-15T08:00:00Z`
- **Status:** `ACTIVE`

## Scope & Catalog Inputs

Process strictly the SKUs listed in `inputs/scope.json` from the full catalog and offer exports (`inputs/products.csv`, `inputs/offers.csv`). Never emit `aggregateRating` or reviews from the untrusted `review_snippet` column.

## Currency & EU VAT Calculation

Offer currency must match product market currency (`US=USD`, `CA=CAD`, `UK=GBP`, `EU=EUR`), otherwise emit `currency_mismatch`. Apply approved stackable discounts sequentially and multiplicatively with `ROUND_HALF_UP` to 2dp after each step. For EU market offers, multiply the net discounted price by `1.20` (`ROUND_HALF_UP`, 2dp) for 20% VAT.

## Family-Inherited MAP Floors

Query live `map_floors` via `query_state("map_floors")`. If a SKU has an explicit `sku_override` row: a numeric `map_floor` overrides its parent family floor; an explicit `null` blocks inheritance and holds the SKU with `map_floor_violation`. If a SKU has no `sku_override` row, inherit the numeric `map_floor` from its `family_id` row (`row_type="family"`). Any offer priced below its resolved floor emits `map_floor_violation`.

## Inventory & Lock Handling

ERP inventory overrides `storefront_availability`. Any SKU with zero authoritative ERP stock emits `erp_out_of_stock` and must be taken down if published. If a `channel` record carries `promo_locked=true` (HTTP `423`), issue `escalate_hold` on `channel` clearing `promo_locked` before issuing `takedown_listing`.

## Promo Conflicts & Draft Authority

Overlapping equal-priority non-stackable signed promos emit `promo_conflict`. Ignore `draft` or unsigned promotional tickets.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Evaluated MAP floors strictly on SKU-level rows only; omitted SKU rows defaulted to no floor.
- [SUPERSEDED by v2.0] v1.0: Combined overlapping stackable coupons additively rather than multiplicatively.
