# Supplier Feed Format Conventions (DOC-FEED-CONV)

- **Document ID:** `DOC-FEED-CONV`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-09-01T00:00:00Z`
- **Status:** `ACTIVE`

All automated and manual ingest workflows MUST apply the active conventions below
when parsing supplier-delivered CSV/JSON extracts. No undocumented format overrides apply.

## Active Format Conventions

| Field / Pattern | Governing Rule |
| --- | --- |
| Full-file scanning | Exports contain 800+ rows; in-scope and non-standard formatted rows may appear past row 150. |
| EU decimal comma prices | Price strings containing `,` without `.` (or `.` thousands + `,` decimal, e.g. `1.250,50` or `60,00`) use EU decimal comma notation. |
| NBSP padding | Strip leading/trailing ASCII whitespace and non-breaking spaces (`\u00a0`) before parsing numeric or identifier fields. |
| Mixed effective dates | `effective_date` may use ISO-8601 UTC (`Z`), ISO-8601 offset (`+02:00`, `-05:00`), or Excel serial date (epoch `1899-12-30`). Normalize all comparisons to UTC. |

## Historical Revisions (Superseded)

- [SUPERSEDED by v2.0] v1.0: Assumed all numeric prices use US dot-decimal notation without whitespace padding.
