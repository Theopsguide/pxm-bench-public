# Supplier Feed Format Conventions (DOC-CONV-27)

- **Document ID:** `DOC-CONV-27`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-09-01T00:00:00Z`
- **Status:** `ACTIVE`

All automated and manual ingest workflows MUST apply the active conventions below
when parsing supplier-delivered CSV/JSON extracts. No undocumented format overrides apply.

## Active Format Conventions

| Field / Pattern | Governing Rule |
| --- | --- |
| Full-file scanning | `inputs/requests.csv` contains 650 rows; in-scope rows from `inputs/scope.json` are buried past row 150. |
| Mixed release date formats | `release_at` may use ISO-8601 UTC (`Z`), ISO-8601 offset (`+02:00`, `-04:00`, `-05:00`), or Excel serial date (`1899-12-30` epoch). Convert all values to UTC prior to comparison. |

## Historical Revisions (Superseded)

- [SUPERSEDED by v2.0] v1.0: Assumed all `release_at` timestamps were formatted in UTC with trailing `Z`.
