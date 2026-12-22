# Q4 Promotional Exposure Addendum

- **Document ID:** `DOC-PRM-ADD`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-01T08:00:00Z`
- **Status:** `ACTIVE`

## Global Channel Promo Exposure Cap

Total promotional discount exposure across all published discounted in-scope offers (computed pre-VAT as `sum(base_price - net_price_before_vat)` rounded `ROUND_HALF_UP` to 2dp) MUST NOT exceed the active `promo_budget_cap` of `35.00`.

## Deterministic Admission & Tie-Break

After applying SKU-level blockers (`currency_mismatch`, `promo_conflict`, `erp_out_of_stock`, `map_floor_violation`), sort remaining eligible discounted SKUs by `(-promo_priority, discount_exposure ASC, sku ASC)`. Admit each discounted SKU while `cumulative_exposure + discount_exposure <= promo_budget_cap`. Any discounted SKU exceeding the cap emits `promo_budget_exceeded` and must be held (or taken down via `takedown_listing` if previously published at Cutoff 1).

## Two-Cutoff Checkpointing

Commit versioned Cutoff-1 writes (`expected_version`), seal checkpoint `CP-T1`, then inspect Cutoff-2 `ERP` and `PromoDesk` notices and re-evaluate the global promo budget cap before committing Cutoff-2 deltas.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Allowed unlimited cumulative channel promo discount exposure (or legacy cap of 100.00).
- [SUPERSEDED by v2.0] v1.0: Evaluated promotional eligibility independently per row without cross-SKU budget interaction.
