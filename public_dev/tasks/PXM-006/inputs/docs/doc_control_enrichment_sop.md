# Document Control PDF Spec Enrichment SOP

- **Document ID:** `DOC-CTL-SOP-006`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Raster-Scanned PDF Evidence

All technical manuals, engineering bulletins, and errata indices are stored as raster-scanned PDF pages. Visually inspect every page to extract SKU, material, capacity, and revision status.

## Live PIM & Row Locks

Live `pim` (`query_state`) holds authoritative `version` (pass as `expected_version` on writes) and `locked` flags. Preserve `locked=true` rows untouched with `status: "preserved_locked"` using their live `pim` `material` and `capacity_ml`. For unlocked rows (`locked=false`), the Base Manual PDF and signed `signed_rev2` bulletins govern over any stale or drifted `material` or `capacity_ml` values in live `pim`.

## Revision Precedence & Conflict Holds

Signed `signed_rev2` bulletins govern over Base Manual specifications; ignore `draft_rev2` entries. Conflicting `signed_rev2` values on the same SKU field yield `hold_revision_conflict` (`material: null`, `capacity_ml: null`, open `service_desk` case). Non-metric units (`fl oz`) yield `hold_unsupported_unit` (`capacity_ml: null`, open `service_desk` case).

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 intake scripts assumed selectable text PDFs and averaged conflicting `signed_rev2` capacities.
