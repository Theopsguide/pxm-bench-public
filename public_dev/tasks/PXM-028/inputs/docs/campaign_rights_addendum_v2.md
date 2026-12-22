# Campaign Rights Settlement & Placement Addendum

- **Document ID:** `DOC-CMP-ADD`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Two-Cutoff Settlement & Lock Handling

Check the Cutoff-1 pending settlement register before approving proofs: defer `approve_asset` for any rendition marked pending settlement until Cutoff-2 arbitration settles. Always follow reissue chains strictly within the active campaign account (`scope.json`), deduplicate identical ledger rows, and apply the highest signed decision number for reversals. Ignore wrong-account notices and informal emails. Preserve unrelated existing proof rows untouched. At Cutoff 2, re-query `proofs`: clear any `campaign_locked=true` flag (`423 active_campaign_lock`) via `escalate_hold` FIRST before issuing `revoke_asset` on voided licenses.

## Paid-Social Placement Portfolio Optimization

From `inputs/placements.csv`, select a feasible subset backed strictly by eligible (non-rejected) Cutoff-2 assets, respecting `placement_caps` in `inputs/scope.json` (`budget_k`, `slot_hours`) and at most one tier per `asset_id`. Maximize `(sum(reach_score) DESC, count DESC, sorted placement_id ASC)`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Allowed greedy placement allocation by reach score without checking cross-asset budget and slot-hour caps.
