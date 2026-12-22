# Static HTML Visibility & JSON-LD Extraction Specification

- **Document ID:** `DOC-PDP-VIS-005`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Authoritative Expected Values

Authoritative expected `color`, `capacity_ml`, and `pack_qty` values come from live `pim` (`query_state`), which supersedes stale `inputs/pim.csv` exports.

## Visibility Grammar

An HTML element is non-visible if and only if the element or any ancestor has `hidden`, `aria-hidden="true"`, inline `style` matching `display\s*:\s*none|visibility\s*:\s*hidden`, `data-active="false"`, or class `tab-panel--inactive`. Ignore recommendation cards (`class="rec-card"`).

## Unit & Schema Normalization

Convert metric liter values (`0.45 L` or `0,45 L`) to integer milliliters (`450`). Match JSON-LD `ProductGroup.hasVariant` entries strictly by exact `sku` (supporting array `@type`).

## Capture Status Classification

Classify each capture strictly as `ok`, `partial` (HTML ok but JSON-LD absent), `soft_404`, `http_404`, or `http_503`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 parser evaluated hidden tab panels and stale CSV values directly.
