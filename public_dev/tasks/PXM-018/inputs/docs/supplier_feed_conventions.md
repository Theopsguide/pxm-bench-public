# Supplier Feed Format Conventions (DOC-FEED-18)

- **Document ID:** `DOC-FEED-18`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-09-01T00:00:00Z`
- **Status:** `ACTIVE`

All automated and manual ingest workflows MUST apply the active conventions below
when parsing supplier-delivered CSV/JSON extracts. No undocumented format overrides apply.

## Active Format Conventions

| Field / Pattern | Governing Rule |
| --- | --- |
| Full-file scanning | `inputs/products.csv` contains 640 rows; in-scope rows from `inputs/scope.json` are buried past row 150. |
| NBSP trimming | Strip leading/trailing ASCII whitespace and non-breaking spaces (`\u00a0`) from numeric fields such as `capacity_ml` before assembling titles. |

## Historical Revisions (Superseded)

- [SUPERSEDED by v2.0] v1.0: Assumed clean ASCII whitespace in catalog exports.
