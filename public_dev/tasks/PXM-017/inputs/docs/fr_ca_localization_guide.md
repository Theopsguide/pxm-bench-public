# French Canada Localization & Terminology Standard

- **Document ID:** `DOC-LOC-FRCA`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-05T12:00:00Z`
- **Status:** `ACTIVE`

## Structured Field Actions

Zero free-prose output: emit structured `field_actions` (`title_action`, `description_action`, `pack_label`, `unit_display`), `status` (`approved`, `needs_review`, or `blocked_missing_term`), `missing_glossary_terms`, and `normalized_capacity`. Pre-approved rows whose source facts are unchanged keep `title_action="KEEP"`, `description_action="KEEP"`, `pack_label="KEEP"`, `status="approved"` and MUST NOT be mutated in `PIM.pim`.

## Action Vocabularies & Formatting

`title_action`: `"KEEP"` (unchanged approved), `"REVISE_CHANGED_FACT"` (partial source revision), `"HOLD_MISSING_TERM"` (missing glossary term), or `"APPLY_TERM:<canonical_fr_CA_term>"` (draft/missing rows with approved `product_term`). `description_action`: `"KEEP"`, `"HOLD_MISSING_TERM"`, or `"APPLY_TM_FR_CA"`. `pack_label`: `"KEEP"` for unchanged approved rows, else `"boîte de <pack_count>"` (never `fr-FR` regional memory wording). `unit_display` and `normalized_capacity`: metric capacity in `L` with comma decimal and space before `L` (e.g., `0,5 L`, no redundant trailing zeros).

## Partial Revisions & Missing Terms

Query live `PIM.pim` via `query_state("pim")` before committing versioned `upsert_pim` updates (`expected_version`) for modified SKUs only. Partial-fact revisions from signed `TMS` notices downgrade ONLY the changed span (`REVISE_CHANGED_FACT`) and set status to `needs_review`, leaving unchanged approved spans `KEEP`. Check every term in `product_term` AND `component_terms` (`|`-delimited) against signed `fr-CA` glossary records; if any lacks an approved entry, emit `HOLD_MISSING_TERM`, `status="blocked_missing_term"`, and sorted `missing_glossary_terms`. Ignore wrong-market `fr-FR` bundles and `draft` glossary entries.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Allowed fallback reuse of `fr-FR` regional memory phrasing on Canada `fr-CA` listings.
- [SUPERSEDED by v2.0] v1.0: Formatted metric capacity with dot decimals (`0.5 L`).
