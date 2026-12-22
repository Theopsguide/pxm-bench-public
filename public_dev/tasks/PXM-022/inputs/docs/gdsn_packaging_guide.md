# GDSN Packaging Hierarchy & GTIN-14 Validation Guide

- **Document ID:** `DOC-GDSN-PKG`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-02T09:00:00Z`
- **Status:** `ACTIVE`

## GTIN-14 Check Digit & Leading Zeros

Validate GS1 Modulo-10 check digits on `each_gtin`, `inner_gtin`, and `master_gtin`. Invalid check digits block the offending column with `reason: "invalid_gtin"`. Always preserve leading zeros verbatim.

## Cross-Level GTIN Uniqueness

Within every row, `each_gtin`, `inner_gtin`, and `master_gtin` must be pairwise distinct. When a GTIN repeats a higher-precedence level (`each_gtin` > `inner_gtin` > `master_gtin`), emit `duplicate_gtin_conflict` on the repeating lower-precedence column.

## Unit Conversions & Ambiguity

Exact mass conversion factors: `g=1`, `kg=1000`, `mg=0.001`, `lb=453.59237`, `oz_wt=28.349523125`. `fl_oz` is volume (`unsupported_unit` on `each_net_g`). Unspecified `oz` is ambiguous (`ambiguous_unit` on `each_net_g`). Any `unknown`-locale numeric value containing `,` emits `ambiguous_decimal` on `each_net_g`.

## Pack Hierarchy & Physical Mass Checks

Positive integer `units_per_inner` and `inners_per_master` are required; zero, negative, or fractional values emit `invalid_pack_count`. Use unrounded `Decimal` propagation (`inner_net = each_net * units_per_inner`, `inner_gross = inner_net + inner_tare`, `master_net = inner_net * inners_per_master`, `master_gross = inner_gross * inners_per_master + master_tare`). Round `ROUND_HALF_UP` to 2dp ONLY at output. When `reported_inner_gross_g` is present and strictly less than unrounded `inner_net_g`, emit `physical_mass_violation` on `inner_gross_g` and leave `inner_gross_g` and `master_gross_g` blank (`""`).

## Blank-Never-Zero Rule

Compute every tier whose own inputs are valid even on held rows. Leave tiers depending on a blocked/invalid upstream field blank (`""`), never `"0"`.

## Live Registry Synchronization

Query live `PIM.gtin_registry` via `query_state("gtin_registry")`. For any registry row that is blocked: if `syndicated_locked=true`, call `escalate_hold` FIRST to clear the `423 active_syndication_lock`, then `upsert_pim` setting `status="held"`. For any unblocked registry row with live `version > 1`, call `upsert_pim` setting `status="normalized"`, `each_net_g`, and `master_gross_g`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Allowed placeholder `0.00` values in blocked numeric hierarchy cells.
- [SUPERSEDED by v2.0] v1.0: Validated GTIN-14 check digits only without checking cross-level duplicate GTIN conflicts or reported gross < net mass violations.
