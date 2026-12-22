# MDM Partial Unmerge & ASIN Redirect Addendum v2.0

- **Document ID:** `DOC-MDM-ADD-003`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## ASIN Redirects

Redirect active retail ASINs of absorbed records to their cluster survivor in `channel` and list them in `asin_redirects`.

## Cutoff-2 Partial Unmerge

When a signed `mdm` notice revokes a crosswalk edge splitting a previously merged cluster, reinstate the detached component's survivor in `pim` (`reinstate_record`), update absorbed members' `survivor_id`, and selectively redirect only detached records' active ASINs.

## New GTIN Collisions

Escalate any cluster flagged with a Cutoff-2 GTIN collision notice to `service_desk` and add it to `holds`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 addendum dissolved the entire cluster and dropped all ASIN redirects upon a single edge revocation.
