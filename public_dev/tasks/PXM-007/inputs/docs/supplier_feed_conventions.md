# Supplier Feed Format Conventions (DOC-SUP-CONV-007)

- **Document ID:** `DOC-SUP-CONV-007`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

All automated and manual ingest workflows MUST apply the active conventions below
when parsing supplier-delivered CSV/JSON extracts. No undocumented format overrides apply.

## Active Format Conventions

| Field / Pattern | Governing Rule |
| --- | --- |
| Whitespace & Encoding | Strip UTF-8 BOM (`\ufeff`), leading/trailing ASCII whitespace, and non-breaking spaces (`\u00a0` / NBSP) from all string and numeric fields before validation or deduplication. |
| Compound Pack Expressions | Inner/case pack strings such as `12x500 ml`, `6 x 0.25 kg`, or `4X250g` express `<pack_qty> x <unit_value> <unit>`. Parse `pack_qty` as integer count and convert `unit_value` using the stated metric/imperial unit (`g`, `kg`, `oz`) with `ROUND_HALF_UP` to integer grams. |
| European Decimal Commas | Numeric fields formatted with EU separators use `.` as thousands grouping and `,` as decimal separator (e.g., `1.250,50` -> `1250.50`, `0,450` -> `0.450`). Standard US decimals use `.` without grouping commas. |
| Timestamp & Date Variants | Dates may appear as ISO-8601 UTC (`...Z`), ISO-8601 with numeric UTC offset (`+02:00`, `-05:00`), or Excel serial day numbers (epoch `1899-12-30` UTC). Convert all timestamps to UTC before cutoff comparison. |
| Long-Tail Row Ordering | Automated ERP exports place routine baseline rows first; exception, conflict, and legacy-format rows may appear anywhere beyond row 150. Scan every row in full before deciding actions. |
| Near-Collision Identifiers | Never match SKUs, vendor codes, or dossier IDs by prefix truncation or substring search; always compare trimmed exact identifiers (preserving leading zeros and suffixes). |

## Historical Revisions (Superseded)

- [SUPERSEDED by 2.0] Legacy v1.0 feeds assumed strictly ASCII spaces, US decimal points, and UTC `Z` timestamps only.
- [SUPERSEDED by 2.0] Legacy v1.0 intake scripts sampled only the first 100 rows during quick triage.
