# Legacy PIM Migration & Field-Lock SOP

- **Document ID:** `DOC-PIM-MIG`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-01T09:00:00Z`
- **Status:** `ACTIVE`

## Scope & Delta Extraction

Compare every importable (non-blocked) in-scope record listed in `inputs/scope.json` from `inputs/legacy.json` (in-scope records appear past index 150) against `inputs/current_pim.json` using `inputs/mappings.csv` (`source_path`, `target_field`, `transform`). Emit rows in `changes.csv` ONLY for fields with `transform != "none"` whose transformed value differs from `current_pim.json[id][target_field]`. Omit no-op fields and omitted source keys.

## Field Transform Rules

`null` with `null_to_empty` emits `""`; numeric `0` with `zero_to_str` emits `"0"`; `material_code` maps via `inputs/vocabulary.json` plus signed `Governance` vocabulary amendments (`vocab_map`); `weight_kg` multiplies by `1000` rounded `ROUND_HALF_UP` to 2dp (`kg_to_g_2dp`). Exact `source` column syntax: `legacy.json#<id>.<source_path>`.

## Locked Fields & Live Versions

Query live `PIM.pim` via `query_state("pim")` to obtain exact `expected_version` before every `upsert_pim`. Honor `locked_fields` from signed `Governance` notices; never overwrite locked attributes.

## Blockers & Topological Import Order

Block any deferred parent (`deferred_parent`), any child whose parent is deferred (`blocked_by_deferred_parent`), any member of a dependency cycle (`cyclic_dependency`), and any record with an unmapped `material_code` (`unknown_material_code`). Emit `import_order` using deterministic Kahn topological sort with ASCII tie-breaking among zero-indegree nodes.

## Two-Cutoff Vocabulary Amendment

Commit Cutoff-1 importable rows that are valid under the baseline vocabulary, seal `CP-T1`, then apply signed Cutoff-2 `Governance` vocabulary amendments and commit newly unblocked records. Ignore draft vocabulary proposals.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Allowed overwriting locked attributes during bulk legacy migration.
- [SUPERSEDED by v2.0] v1.0: Imported records with pending/draft vocabulary mappings prior to Data Steward signoff.
