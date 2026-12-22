# Channel Taxonomy & Kleene 3-Valued Bundle Aggregation Spec

- **Document ID:** `DOC-TAX-SPEC-010`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Recursive 3-Valued Aggregation

Aggregate multi-level nested BOM bundles bottom-up recursively using Kleene 3-valued logic: `powered = OR` (`true` short-circuits `null`), `watt = SUM` over powered children (`null` if any child has `powered=null` or `powered=true` with `watt=null`), `ip_rated = AND` (`false` short-circuits `null`), and `max_voltage_v = MAX` (`>= 36` short-circuits `null`).

## Leaf Classification & Overlap Holds

Evaluate candidate leaves in `inputs/taxonomy.json` by highest `priority_tier`. If `ip_rated` or `watt` resolves to `null`, emit `hold_insufficient_evidence` with `leaf: null`. If two or more leaves match at the top priority tier, emit `hold_overlapping_leaves` with `leaf: null`. Otherwise emit `status: "assigned"` with the single matched `leaf`. Write `assigned` bundles to `channel` using `op: "upsert_record"` (`status: "assigned"`, `leaf`, `watt`), and escalate held bundles (`hold_insufficient_evidence`, `hold_overlapping_leaves`) in `service_desk` via `escalate_hold` (`status: "escalated"`, `reason: "<hold_status>"`).

## Cutoff-2 Recalibration Propagation

Propagate signed `engineering` bench recalibrations recursively through every dependent sub-module, sub-assembly, and top-level kit. When recalibration invalidates a previously assigned `channel` listing, take it down with `op: "takedown_listing"` setting `status: "held"` and `reason: "<hold_status>"` (leaving its prior `leaf` and `watt` fields intact on the `channel` row), update changed `assigned` listings via `op: "upsert_record"`, and escalate newly held bundles to `service_desk`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 classifier treated `null` electrical specs as `false`/`0` instead of Kleene 3-valued `UNKNOWN`.
