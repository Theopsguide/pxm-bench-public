# Master DAM Asset Usage Rights Agreement

- **Document ID:** `DOC-DAM-RIGHTS`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-09-01T00:00:00Z`
- **Status:** `ACTIVE`

## Baseline Technical & Approval Eligibility

Every candidate asset in `inputs/assets.csv` MUST satisfy: `approved=yes`, `min(width, height) >= 1000`, `max(width, height) / min(width, height) <= 2.5`, and if non-square (`width != height`) then effective `derivatives_allowed=yes` (`transform="center_crop"`, else `"none"`).

## Family-Level Grants & SKU Exclusions

Check `inputs/family_grants.csv` for channel rights grants at the `family_id` level. Any SKU listed in `inputs/sku_exclusions.csv` for the active campaign channel overrides its family grant and revokes usage rights (`rights` failure).

## Independent Copyright & Talent-Release Expiry

Usage rights and talent/model releases are tracked independently (`copyright_expires_at` and `talent_release_expires_at`). Compare both against `campaign_end_date` in `inputs/scope.json`: if `copyright_expires_at` is blank or earlier than `campaign_end_date`, emit `rights`; if `talent_release_expires_at` is blank or earlier than `campaign_end_date`, emit `talent_release_expired`.

## Multi-Failure Completeness & Winner Selection

For every ineligible asset, emit ALL failing reason codes sorted lexicographically (`approval`, `aspect_ratio`, `derivative`, `rights`, `size`, `talent_release_expired`). For each `(sku, role)` slot in `inputs/scope.json`, choose the lexicographically smallest eligible `asset_id`; emit `status="gap"` with `asset_id=null` and `transform=null` when none qualify.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Checked only `copyright_expires_at` without verifying independent `talent_release_expires_at` dates.
- [SUPERSEDED by v2.0] v1.0: Applied family-level rights grants uniformly without honoring SKU-level exclusion overrides.
