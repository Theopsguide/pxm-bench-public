# MDM Product Identity Resolution & Survivor Selection SOP

- **Document ID:** `DOC-MDM-SOP-003`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## UOM Bridge Splitting

Normalize record identifiers per `supplier_feed_conventions.md`. Split any crosswalk edge joining records with differing `uom` values and record it under `splits` with `reason: "uom_mismatch"`.

## GTIN Conflict Taint

Any same-UOM connected component containing conflicting verified `gtin14` values must be held (`holds`, `reason: "gtin_conflict"`) and escalated to `service_desk` rather than merged.

## Survivor Selection Tuple

Within each valid same-UOM cluster, select the unique survivor using live `pim` and live `channel` state sorted by `(live_pim_active DESC, active_retail_asin_count DESC, created_utc ASC, record_id ASC)`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 SOP merged records across `each` and `case` UOM boundaries when `vendor_item_no` matched.
- [SUPERSEDED by 2.0] Legacy v1.0 SOP relied on `retail_links.csv` snapshots instead of live `channel` ASIN counts.
