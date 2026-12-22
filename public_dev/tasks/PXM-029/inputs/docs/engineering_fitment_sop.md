# Engineering Accessory Fitment & Supersession SOP

- **Document ID:** `DOC-ENG-FIT`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-01T09:00:00Z`
- **Status:** `ACTIVE`

## Scope & Exact Token Matching

Evaluate every request ID listed in `inputs/scope.json` from the full 600+ row `inputs/requests.csv` (in-scope near-collision rows are buried past row 150). Always match exact SKU and connector tokens — never use prefix or substring matching.

## Directed Graph Semantics

Compatibility edges are strictly directed per `inputs/direction_rules.json`. Never infer reverse edges; any reverse or non-forward request emits `direction_unauthorized`.

## 2-Hop Supersession Verification

Traverse `inputs/supersessions.csv` up to 2 hops. Any accessory SKU reachable along a 1-hop or 2-hop chain containing at least one commercial edge (`fitment_verified=false`) MUST emit `unverified_supersession` and may NOT inherit compatibility.

## Multi-Reason Evaluation

For forward requests, emit ALL applicable reasons sorted lexicographically: `family`, `connector`, `voltage_unknown` (blank `voltage_v`, suppresses `voltage_range`), `voltage_range` (`voltage_min <= voltage_v <= voltage_max`), `lifecycle` (`active`), `excluded` (from `inputs/exclusions.csv`), and `unverified_supersession`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Allowed transitive compatibility inheritance across commercial supersessions after a verified engineering hop.
- [SUPERSEDED by v2.0] v1.0: Permitted prefix matching for connector families and product SKU stems.
