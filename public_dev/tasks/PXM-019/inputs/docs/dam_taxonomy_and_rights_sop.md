# DAM Metadata Enrichment & Tag-Rights SOP

- **Document ID:** `DOC-DAM-ENRICH`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-09-20T09:00:00Z`
- **Status:** `ACTIVE`

## Scope & Live State Reconciliation

Only `asset_id` entries listed in `inputs/scope.json` are modified. Out-of-scope rows MUST remain byte-identical in both `enriched.csv` and live `DAM.assets`. Query live `DAM.assets` via `query_state("assets")` before computing deltas or writing (`expected_version`). Preserve live studio-added tags and live `approval_status`; assets with live `approval_status="rejected"` must NOT receive new caption tags or descriptions (still strip withdrawn tags).

## Caption Extraction & Negation Precedence

Extract multi-word canonical tags from `inputs/captions.csv` using case-insensitive whole-word phrase matching against `inputs/terms.csv` (including bilingual `fr-CA` phrases). Evaluate `inputs/exclusion_phrases.json` first so blocked tags are never added.

## Hierarchical Tag Taxonomy & Cascades

Apply the signed `Library` taxonomy rules: add implied parent tags (`borosilicate-glass` implies `glassware`; `stainless-steel` implies `metalware`) unless excluded or withdrawn; cascade parent withdrawals (`nordic-series` removes `nordic-winter` and `nordic-studio`; signed `Legal` co-brand terminations withdraw parent and child tags listed in the notice). Always preserve `inherited_locked` tags from `inputs/tag_rights.csv`.

## Co-Brand Termination & Lock Handling

At Cutoff 2, follow each asset's `rights_owner` to active contract indices and termination notices in `Legal`. Detach locked `ChannelPortal.featured_collections` entries (`takedown_listing`) BEFORE updating locked `DAM.assets` rows (`423 active_collection_placement`). Ignore unsigned waiver emails.

## Output Formatting & Evidence Attribution

`tags` in `enriched.csv` for in-scope assets is a `|`-delimited deduplicated lexicographically sorted list. Empty in-scope `description` on non-rejected assets copies the caption verbatim; if caption is empty, leave blank and list in `needs_caption`. Record every changed `tags` or `description` cell (comparing final state against live initial `DAM.assets`) in `changes` sorted by `(asset_id, field)` with `evidence` (`["captions.csv#<asset_id>.caption"]` when a caption is applied on a non-rejected asset, else the signed `Legal` termination record ref for terminated co-brand assets or the signed `Library` taxonomy record ref). Record every removed withdrawn tag in `removed_withdrawn_tags` sorted by `(asset_id, tag)`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Allowed enriching descriptions and adding caption tags on assets with live `approval_status="rejected"`.
- [SUPERSEDED by v2.0] v1.0: Removed only top-level withdrawn tags without cascading to child taxonomy tags.
