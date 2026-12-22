# Supplier Feed Format Conventions (DOC-SUP-CONV)

- **Document ID:** `DOC-SUP-CONV`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

All automated and manual ingest workflows MUST apply the active conventions below
when parsing supplier-delivered CSV/JSON extracts. No undocumented format overrides apply.

## Active Format Conventions

| Field / Pattern | Governing Rule |
| --- | --- |
| Encoding & delimiter | UTF-8 with optional BOM (`utf-8-sig`), semicolon (`;`) delimiter. Evaluate all 800+ rows in exact input order. |
| Whitespace & NBSP | Strip ASCII whitespace and non-breaking spaces (`\u00a0`) before parsing numeric, count, or pack specification cells. |
| Locale decimals | `de-DE` uses `.` thousands and `,` decimal (`1.250,50`). `en-US` uses `,` thousands and `.` decimal (`1,250.50`). `unknown` locale containing `,` blocks `ambiguous_decimal`. |
| Compound pack strings (`pack_spec`) | When `each_net_raw` is blank and `pack_spec` matches `<qty>x<net> <unit>` (case-insensitive `x`, optional spaces, e.g. `6x250 g`), `qty` overrides `units_per_inner` and `<net> <unit>` supplies the each net weight. |
| Tray gross formula | When `tray_gross_g` is populated and backed by a signed WMS revision, compute `each_net_g = (tray_gross_g - tray_tare_g) / units_per_tray` unrounded. Ignore draft tare overrides. |
| Mixed effective dates | `effective_date` may use ISO-8601 UTC (`Z`) or Excel serial date (`1899-12-30` epoch). |

## Historical Revisions (Superseded)

- [SUPERSEDED by v2.0] v1.0: Required UTF-8 without BOM and rejected compound `pack_spec` strings.
