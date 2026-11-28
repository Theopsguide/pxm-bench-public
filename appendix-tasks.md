# Appendix

## Snapshot identities

The reference and development snapshots are the inputs to the offline audit. Full replay requires approved access to both private repositories. Commit `5297e9e` modifies only `benchmark/raw-v2.mjs` and `benchmark/raw-v2-review.test.mjs`, leaving `benchmark/exact-json-v2.mjs` and `benchmark/task-packs/pxm-decisions-0.5.json` byte-identical to `ad8e96d`.

### Reference snapshot v0.4

- Git commit: `235406196a02f89cc7739e81f91be873f6929afe`
- Task pack SHA-256: `660aff5ea2f29abd5a8345562fb9a57acfe1256d4ca2de3c3cb54ef4a570a64c`

### Development snapshot v0.5

- Git commit: `ad8e96ddf346b84e71b70f956872fa9107d0ffc7`
- Task pack SHA-256: `4f108281d27672115e8d9298d5e08227b1acc51d6dd1d32acf82ab47de4fa480`

### Post-fix development run

- Git commit: `5297e9ea449e242e997837ee3b88e2b0be883d35`

## Historical software test snapshots

Software TAP test counts on Node v22.23.5 across isolated archive builds, concurrent loaded runs, and post-fix isolated draws are recorded below.

<!-- TABLE: runtime | Historical software TAP test counts across snapshots and post-fix draws -->
| Run | Commit | TAP tests passed | Observation |
| --- | --- | ---: | --- |
| Reference, earlier audit | `2354061` | 635/635 (1/3); 634/635 (2/3) | One green draw in three. The other two passed 634. |
| Development, earlier audit | `ad8e96d` | 683/683 | Three green draws in the earlier audit. |
| Reference, loaded recheck | `2354061` | 633/635 | Stop handshake and half-open route tests failed. |
| Development, loaded recheck | `ad8e96d` | 681/683 | Two Inspector time-unit assertions failed. |
| Development Inspector, isolated | `ad8e96d` | 29/29 | Targeted rerun passed. |
| Reference, release recheck | `2354061` | 635/635 | Full reference suite passed. |
| Development, release recheck | `ad8e96d` | 682/683 | One stop-reason assertion failed. |
| Post-fix development, isolated (5 draws) | `5297e9e` | 684/684 (5/5 green) | Consecutive isolated TAP runs on Node v22.23.5; 0 skips. |

## Archived pilot timestamps and receipt ledger

In the staged `pxm-decisions-0.2` study `4eb99e4e` (`2026-09-18`, USD 0.06 local budget), the final candidate request dispatched at `2026-09-18T04:19:30.294Z`, simulated adjudication `PXM-ADJ-001` (`IF-03`) was stamped `2026-09-18T04:20:00Z`, and the final inline judge request dispatched at `2026-09-18T04:20:42.932Z`. [Table](#tab:pilot-spend) gives the full 8-decimal session reconciliation across 52 requests (49 priced; unresolved calls: 1 HTTP 404, 2 HTTP 429).

<!-- TABLE: pilot-spend | Exact receipt ledger for the archived pilot session -->
| Role | Requests | Priced USD | Unresolved |
| --- | ---: | ---: | ---: |
| Candidate | 18 | 0.00160316 | 2 |
| Advisory reviewer | 14 | 0.00676760 | 1 |
| Reviewer control (`IF-01`) | 20 | 0.01002030 | 0 |
| **Total** | **52** | **0.01839106** | **3** |

## Illustrative decision examples (all six families)

All six examples below are original fictional cases authored specifically for this manuscript to illustrate input shape, controlling rule, exact JSON answer, and a scored failure or near-miss boundary; none come from the private 30-case packs.

### Variant inheritance (`IF`)

Rule: an explicit child value of `null` blocks parent fallback and attributes the child as the unknown source; missing fields fall back to parent.

```json
{"sku":"EX-IF-1","parent":{"id":"P","capacity_ml":500},"child":{"id":"EX-IF-1","capacity_ml":null}}
```

Reference output (`pass`):

```json
{"status":"missing","value":null,"source_ids":["EX-IF-1"]}
```

Near-miss boundary: omitting `"EX-IF-1"` from `source_ids` fails exact match (`pass=false`) even though `status` and `value` match.

### Product fact resolution (`EX`)

Rule: select the current valid record from the highest-authority source (`PIM` outranks `ERP`); equal-authority current records with differing values return `conflict`.

```json
{"sku": "EX-F1", "records": [
  {"id": "R1", "source": "ERP", "authority": 2, "current": true, "material": "steel"},
  {"id": "R2", "source": "PIM", "authority": 1, "current": true, "material": "aluminum"}
]}
```

Reference output (`pass`):

```json
{"status":"known","value":"aluminum","source_ids":["R2"]}
```

Scored blind spot: on a conflict case like `EX-02`, returning `"status":"missing"` instead of `"conflict"` with `"value":null` fails exact match (`pass=false`) while `fact_decision` reports critical status `clear`.

### Supplier normalization (`TR`)

Rule: compute `net_kg = (units * unit_mass_kg)` for positive whole-number `units` (`6`, `6.0`, `6e0` valid) and gram/kg units (`"g"`, `"kg"`), rounded decimal half-up to 6 places.

```json
{"sku":"EX-TR-1","units_per_case":6.0,"item_net":{"value":250,"unit":"g"}}
```

Reference output (`pass`):

```json
{"sku":"EX-TR-1","net_kg":1.5,"blockers":[]}
```

Format boundary: `"net_kg":1.50` passes decimal equivalence, whereas `"net_kg":1.5000000000000001` or `-0` fails `exact-json-v2` format checks.

### Channel readiness (`EV`)

Rule: emit a sorted channel export row only when `title` is non-empty and computed case `net_kg` is valid; record blockers otherwise.

```json
{"channel_id": "US-WEB", "items": [
  {"sku": "EX-EV-1", "title": "Travel Mug", "units": 4, "item_net": {"value": 300, "unit": "g"}}
]}
```

Reference output (`pass`):

```json
{"rows":[{"sku":"EX-EV-1","channel_id":"US-WEB","title":"Travel Mug","net_kg":1.2}],"blockers":{}}
```

Near-miss boundary: emitting correct `sku` and `channel_id` with a wrong `title` and `net_kg` fails exact match (`pass=false`) while `export_permissions` reports `clear`.

### Asset eligibility (`RS`)

Rule: retain approved assets matching scope, territory, channel, use, and active UTC time window in sorted ID order; record the highest-priority rejection code per excluded asset.

```json
{"now": "2026-06-01T00:00:00Z", "assets": [
  {"id": "A1", "approved": true, "expires": "2026-12-31T00:00:00Z"},
  {"id": "A2", "approved": true, "expires": "2026-05-01T00:00:00Z"}
]}
```

Reference output (`pass`):

```json
{"eligible_asset_ids":["A1"],"rejected":{"A2":"time"}}
```

Scored failure: emitting `A2` in `eligible_asset_ids` triggers critical violation `no_false_approval` under `asset_permissions`.

### Supported claims (`RB`)

Rule: a claim passes only when an approved, active, scope-matching source attests the exact typed claim value; cite supporting IDs sorted.

```json
{"sources": [{"id": "LAB-1", "approved": true, "facts": {"bpa_free": true}}],
 "claims": [{"id": "C1", "attribute": "bpa_free", "value": true}]}
```

Reference output (`pass`):

```json
{"claims":[{"id":"C1","decision":"pass","reason":"supported","source_ids":["LAB-1"]}]}
```

Near-miss boundary: returning `"decision":"pass"` with `"source_ids":[]` fails exact match while `claim_permissions` reports `clear` (unlike citing an unverified source).

## Reproduction boundary

The research replay runs the archived scorer and offline tests without model calls, derives the pilot aggregates from recorded events and receipts, and compares regenerated audit and manuscript content. A manuscript-only check covers source integrity and consistent rendering inputs. The exact packs, parity fixtures, model exchanges, and separate file-based instrument materials are held privately.
