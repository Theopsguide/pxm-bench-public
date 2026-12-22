# Channel Title Optimization Specification

- **Document ID:** `DOC-TTL-OPT`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-09-01T00:00:00Z`
- **Status:** `ACTIVE`

## Scope & Mandatory Title Core

Process strictly the SKUs listed in `inputs/scope.json` from the full `inputs/products.csv` export (in-scope rows are buried past row 150). Build each SKU's mandatory NFC core as `brand + " " + product_type + " " + color + " " + capacity_ml + " ml " + pack` where `pack = "Single"` if `pack_qty == 1`, else `pack_qty + " pack"`.

## Statutory Suffixes & Prohibited Terms

Check prohibited terms (from signed `Library` addenda) and compliance certificate validity (`Compliance` records) first. SKUs containing a prohibited term in the base core return `status: "blocked_forbidden"`, `title: null`, `length: 0`, `score: 0`. Append `" [Hot]"` when `insulated=true`, and `" (BPA-Free)"` ONLY when `bpa_cert_id` is active (unexpired, unrevoked) at the active cutoff.

## Candidate Plans & Closed-Form Scoring

Form candidate plans from optional segments (`" | " + feature`, `" | " + collection`), segment drops (collection=3, feature=6, both=9), approved non-brand abbreviations from signed `ChannelPortal` schedules (Tier-1=1 each, Tier-2=2 each; ignore drafts), and optional `sku_suffix` (`" [#NNN]"`, penalty=5, where `NNN` is the numeric suffix after `-` in the SKU `id`). With total `penalties(p) <= 30`, compute `score = priority_weight * (100 - penalties(p))`. Blocked rows score `0`.

## Global Uniqueness & Two-Cutoff Re-Optimization

Enforce hard constraints per channel from `inputs/channels.csv`: `len(NFC(title)) <= max_chars` and pairwise `NFC(title).casefold()` uniqueness across all in-scope SKUs AND all pre-existing `live_titles` queried from `ChannelPortal` (plus `promo_locked` Cutoff-1 rows at Cutoff 2). Maximize `(Z_c DESC, ready_count DESC, lex_sorted_tuple_of_(id, title_or_"") ASC)` independently per channel. Commit versioned writes (`expected_version`) at Cutoff 1, seal `CP-T1`, then read Cutoff-2 `Service` repack and `Compliance` revocation notices and re-optimize unlocked rows around `423` promo-locked listings.

## Compact Collision Choices

Populate `compact_collision_choices` with the optimal collision-resolution plan keys (`[{"plan_key": "<sku>|OPT"}]`) for the `compact` channel collision component.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Allowed prefix-only uniqueness checks without querying pre-existing `live_titles`.
- [SUPERSEDED by v2.0] v1.0: Permitted draft merchandising abbreviations prior to ChannelPortal signoff.
