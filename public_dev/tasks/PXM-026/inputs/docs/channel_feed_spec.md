# Coupled Channel Feed & Retraction Specification

- **Document ID:** `DOC-CHN-FEED`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-01T08:00:00Z`
- **Status:** `ACTIVE`

## Scope & Category Schema Gates

Evaluate strictly the SKUs listed in `inputs/scope.json` from the full `inputs/products.csv` export (in-scope rows are buried past row 150). Baseline requirements: `lifecycle=active`, `price_usd > 0`, and the lexicographically smallest eligible `main` US-rights image from `inputs/assets.csv` (`approved=yes`, `rights_us=yes`). Copy `image_path` verbatim from the selected asset row. Conditional requirements from signed `ChannelPortal` addenda: `category=powered` requires `voltage_v > 0` AND `safety_cert=approved`; `category=food_contact` requires `bpa_free_evidence=approved`.

## Coupled Channel Receipt Reconciliation

Query live `ChannelPortal.channel` via `query_state("channel")` and inspect signed `TradingPartners` receipts and `Compliance` withdrawals. Leave unchanged previously accepted `Harbor_US` rows untouched (`harbor_action: "skip_already_accepted"`, omit from `harbor_feed.csv`, still include in `apex_feed.csv`).

## Retractions & Lock Handling

For previously accepted `Harbor_US` rows that become blocked (e.g., signed evidence withdrawal), emit `harbor_action: "retract"` and include them in `retraction_queue.csv`. If a row carries `receipt_locked=true`, call `escalate_hold` FIRST to clear the `423 active_receipt_lock`, then `takedown_listing`. Publish newly eligible rows (`publish_channel`, `expected_version=0`).

## CSV & Identifier Preservation

Preserve CSV quoting, ampersands, quotes, and leading-zero SKUs verbatim. Ignore unsigned vendor waiver emails.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Resent previously accepted unchanged rows on every full feed push.
- [SUPERSEDED by v2.0] v1.0: Allowed issuing `takedown_listing` directly on `receipt_locked` records without escalating a hold first.
