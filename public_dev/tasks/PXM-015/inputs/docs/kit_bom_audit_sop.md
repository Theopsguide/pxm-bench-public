# Kit Photo BOM Reconciliation & Selective Recall SOP

- **Document ID:** `DOC-KIT-BOM-015`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Per-Kit Visual Component Counting

Inspect each individual legend-free tabletop kit PNG in `inputs/kits/`. Count every rendered component strictly within its own kit; never pool spare parts across kits. Distinguish `battery_18v` (green band, `18V`) from `battery_24v` (blue band, `24V`).

## Discrepancy Classification

Compare visual counts against `inputs/kit-bom.csv` and classify each kit strictly as `released`, `hold_missing` (only missing parts), `hold_extra` (only extra parts), `hold_mixed` (both missing and extra parts), or `quarantined_lot_recall`.

## Cutoff-2 Recall & ECO Ordering

At Cutoff 2, check `qa` for selective lot recalls and `erp` for signed engineering change orders (`ECO`). Take down live `channel` listings strictly for kits belonging to recalled assembly lots before quarantining them in `wms` (passing live `expected_version`), leaving unaffected safe lots live. Release kits legitimized by signed ECOs, publish them to `channel`, and close their `service_desk` hold ticket.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 workflow relied on text legends listing rendered part counts below each panel.
- [SUPERSEDED by 2.0] Legacy v1.0 recall handling quarantined all battery-equipped kits regardless of specific assembly lot.
