# DAM Creative Pixel Verification & Derivative Crop Rights Policy

- **Document ID:** `DOC-DAM-RTS-012`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Pixel Truth Over Captions

Always verify actual master PNG pixel content rather than manifest captions for restricted props (e.g., wine glass/bottle alcohol imagery banned on `US` paid social placements) and promotional badge overlays (`SALE`, percentage-off badges, etc., banned on `Retail_PDP`).

## Authorized Derivative Crops

A cropped derivative removing a promotional overlay is eligible for `Retail_PDP` only when its master creative holds `derivative_crop_ok=true` in signed `legal` talent-release grants.

## Edge CDN Synchronization

Publishing at Cutoff 1 populates live edge copies in `cdn_cache` keyed `EDGE-<slot_id>`. Withdrawals must synchronize `channel` and `cdn_cache` (and revoke the master in `dam` only for global master withdrawals).

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 review workflow relied solely on `manifest_caption` text in `asset-manifest.csv`.
