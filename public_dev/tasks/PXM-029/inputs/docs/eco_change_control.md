# ECO Change Control & Live Bundle Takedown SOP

- **Document ID:** `DOC-ECO-CTL`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-01T09:00:00Z`
- **Status:** `ACTIVE`

## Signed ECO Authority

Apply only signed `Engineering` ECO spec updates effective at the active cutoff. Ignore `draft` or unsigned proposals. Query live `PIM.relationships` before committing and preserve pre-existing valid live links untouched.

## Two-Cutoff Dependency Takedown

At Cutoff 1, commit newly approved compatibility links (`expected_version=0`) and seal `CP-T1`. At Cutoff 2, re-evaluate all in-scope requests under signed ECO downgrades. For every invalidated live relationship, query `accessory_bundles` and execute `takedown_listing` on ALL active dependent bundles (`423 active_pdp_bundle`) FIRST, then execute `delete_record` on the invalidated `PIM.relationships` row.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Allowed deleting a live compatibility relationship prior to detaching dependent storefront bundle widgets.
