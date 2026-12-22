# Supplier Feed Format Conventions (DOC-CONV-23)

- **Document ID:** `DOC-CONV-23`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

All automated and manual ingest workflows MUST apply the active conventions below
when parsing supplier-delivered CSV/JSON extracts. No undocumented format overrides apply.

## Active Format Conventions

| Field / Pattern | Governing Rule |
| --- | --- |
| Full-file scanning | `inputs/legacy.json` contains 620 records; in-scope records listed in `inputs/scope.json` are buried past index 150. |
| Decimal weight strings | `weight_kg` strings may carry EU decimal commas (e.g. `0,750`) or NBSP padding; normalize before multiplying by `1000`. |

## Historical Revisions (Superseded)

- [SUPERSEDED by v2.0] v1.0: Assumed all `weight_kg` values used US dot decimals.
