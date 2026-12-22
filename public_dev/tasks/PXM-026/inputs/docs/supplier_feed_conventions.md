# Supplier Feed Format Conventions (DOC-CONV-26)

- **Document ID:** `DOC-CONV-26`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

All automated and manual ingest workflows MUST apply the active conventions below
when parsing supplier-delivered CSV/JSON extracts. No undocumented format overrides apply.

## Active Format Conventions

| Field / Pattern | Governing Rule |
| --- | --- |
| Full-file scanning | `inputs/products.csv` contains 680 rows; in-scope rows from `inputs/scope.json` are buried past row 150. |
| Price formatting | `price_usd` may contain EU decimal commas (`25,50`) or NBSP padding (`\u00a0`). Normalize to standard 2dp dot-decimal string in output feeds. |

## Historical Revisions (Superseded)

- [SUPERSEDED by v2.0] v1.0: Assumed US dot-decimal strings without whitespace padding.
