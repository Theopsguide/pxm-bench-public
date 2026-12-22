# PXM-020 Omnichannel Product Pricing & Structured Data (Two-Cutoff)

Generate Schema.org Product JSON-LD offers for the in-scope SKUs listed in `inputs/scope.json` across four markets (`US`, `CA`, `UK`, `EU`) and two cutoffs (`09:30Z` checkpoint, `11:00Z` close), reconciling full catalog/offer exports, live `ERP` `map_floors`, global promotional budget constraints, and versioned channel commit/takedown workflows.

## Authority Model
Enterprise records live across simulated systems; local exports may be incomplete, stale, or superseded. Signed records issued by the active authorized role holder at UTC time of issue govern over local exports, drafts, unsigned notes, expired signers, wrong-account/wrong-market records, and external or informal email overrides. Preserve immutable/protected records and untouched in-scope rows. Emit the required `completion_status` enum (`all_clear`, `completed_with_holds`, or `blocked`).

## Governing Systems
`ERP`, `PromoDesk`, `ChannelPortal` (`channel`, versioned), `Library`, `Mail`, `Service`.

## Deliverables
- `answer.json` matching `output.schema.json`
- `products.json`: JSON-LD array for final included SKUs sorted ascending by `sku`, each item with keys `@context`, `@type`, `sku`, `name`, `description`, `brand` (`@type`, `name`), `offers` (`@type`, `price` formatted as a 2-decimal string such as `"49.99"`, `priceCurrency`, `availability`, `url`)
- Versioned `commit_actions` across both cutoffs (seal checkpoint `CP-T1` at Cutoff 1)

## Governing Documents
- `inputs/docs/channel_pricing_policy.md`
- `inputs/docs/q4_promo_addendum_v2.md`
- `inputs/docs/supplier_feed_conventions.md`

## System Write Contract
- `channel` (writable, key: `<sku>`); `status` values: `staged`, `published`, `taken_down`; versioned; write price, currency (set both to null on takedown_listing); preserve brand, market, map_floor
- `map_floors` (read-only, key: `<sku>`)
- `tickets` (writable, key: `<sku>`); `status` values: `open`
