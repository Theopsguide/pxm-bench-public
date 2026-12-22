# Compliance Certificate & BOM Lot Release SOP

- **Document ID:** `DOC-CMP-SOP-008`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Scanned Certificate Inspection

`inputs/certificates.pdf` is archived as raster-scanned page images. Visually read every page (including component certificates and amendment footnotes) to join `CERT_ROW`, `COMP_CERT`, `EXCLUSION`, and `MASTER_CERT` entries.

## Per-Proposal Blocker Evaluation

Evaluate all applicable blockers for every proposal at each cutoff and sort them alphabetically: `MASTER_CERT_REVOKED` (revoked/expired umbrella certificate), `CERT_LAB_SUSPENDED` (issuing lab suspended after notice cutoff date), `CERT_EXCLUDED_MODEL` (footnote exclusion), `COMPONENT_CERT_BLOCKED` (expired BOM component cert), `LOT_UNRELEASED` (live `qa.released == false`), and `LOT_QUARANTINED` (live `qa.quarantined == true` or Cutoff-2 quarantine notice).

## Cutoff-2 QA Updates

Apply signed Cutoff-2 QA lot quarantines and releases to the evaluated `blockers` list while preserving all other active blockers.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 SOP permitted releasing standalone proposals without verifying BOM component certificates or amendment footnotes.
