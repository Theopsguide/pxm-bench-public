# Supplier Errata, Withdrawals & Pick-Wave Lock Addendum v2.0

- **Document ID:** `DOC-CMP-ADD-002`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Cutoff-2 Batch Withdrawals

Signed supplier errata indexed by `batch_ticket_id` withdraw previously applied Cutoff-1 corrections. Restore pre-Cutoff-1 weights in `pim` (setting `reverted_correction_id`) for unlocked rows.

## Pick-Wave Lock Escalations

When live `pim` reports `pick_locked=true`, do NOT force-revert the weight; escalate via `service_desk.escalate_hold` (`status: "escalated"`, `reason: "pick_wave_locked"`, `correction_id`) and record `pick_wave_locked` in `unresolved_defects`. Because the Cutoff-1 correction remains live in `pim`, keep its `correction_id` in `applied` in addition to listing it in `escalated` and recording `pick_wave_locked` in `unresolved_defects`.

## Account-Scoped Unit Waivers

Signed `compliance` addenda may authorize an alternate unit code strictly for a named account and conversion factor (`ROUND_HALF_UP`). Apply newly authorized corrections at Cutoff 2 and keep non-matching accounts held under `unsupported_unit`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 addendum applied unit-code waivers globally across all supplier accounts.
