# Regional Marketing Claims & Grandfathering Addendum v2.0

- **Document ID:** `DOC-CLM-ADD-007`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Regional Dossier Coverage

Migrated eco-certification claims require an active signed compliance dossier whose scope explicitly covers the SKU's market. `EU`-scoped dossiers do NOT cover `UK` post-Brexit claims. Check `compliance` for active registers and Cutoff-2 revocations indexed by `dossier_id`.

## Legacy Claim Grandfathering

`legacy-premium` is grandfathered (`approved_tags`) only when live `pim.launch_date_utc < 2026-01-01T00:00:00Z`; newer launches move `legacy-premium` to `held_restricted_tags`.

## Material Contradictions & Legal Bulletins

`compostable-commercial` contradicts live `pfas_coated` material flags (`contradicted_tags`). Monitor `legal` for Cutoff-2 regional packaging claim restrictions (such as `resin_code` prerequisites for `recyclable-carton`).

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 addendum allowed `EU` eco-label dossiers to satisfy `UK` listings prior to post-Brexit separation.
- [SUPERSEDED by 2.0] Legacy v1.0 addendum permitted `legacy-premium` based on CSV export date rather than live `pim.launch_date_utc`.
