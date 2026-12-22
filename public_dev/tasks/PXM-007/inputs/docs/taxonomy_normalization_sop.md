# Taxonomy Normalization & Tag Inheritance SOP

- **Document ID:** `DOC-TAX-SOP-007`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Wave Selection & Live PIM Authority

Evaluate only rows in the active review wave (`Q4_REVIEW`) after trimming whitespace/NBSP per `supplier_feed_conventions.md`. Live `pim` (`query_state`) holds authoritative `launch_date_utc`, `material_flags`, `resin_code`, `dossier_id`, and `version`.

## Tag Inheritance & Classification

Combine `family_tags` and `base_tags`. Migrate restricted tags using `inputs/taxonomy_dag.json` (`migrations`). Place tags failing compatibility checks (`incompatible_with`) into `contradicted_tags`, unknown tags into `unsupported_tags`, and unsubstantiated/restricted tags into `held_restricted_tags`. Set SKU `status` to `hold` whenever any of those three lists is non-empty; otherwise `normalized`.

## Channel Publication & Optimistic Concurrency

Publish `normalized` SKUs to `channel`. At Cutoff 2, propagate signed dossier revocations and regional claim bans to `pim` (incrementing `version` with `expected_version`) and take down any invalidated live `channel` listing.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 SOP mapped `eco_cert` identically across all markets without verifying regional dossier scope.
