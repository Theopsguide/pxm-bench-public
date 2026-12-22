# Event-Driven Catalog Update FSM Specification

- **Document ID:** `DOC-EVT-FSM`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## 6-Step Arrival-Order Precedence

Process events in exact arrival order using strict precedence: `1. duplicate_event_id` (mark `event_id` seen on first encounter regardless of outcome, seeded from `inputs/applied_events.json`) `> 2. unknown_sku > 3. stale_version` (`version <= current`, incl. `delete` and `reinstate`) `> 4. deleted_tombstone` (`reinstate` requires an active authorized signer at UTC issue time per signed `Compliance` roster notices, else `unauthorized_reinstatement`) `> 5. protected_field` (atomic reject on immutable fields `sku_code`/`sku`, zero partial writes, no version bump) `> 6. apply`.

## Untouched Scope & Tombstone Commits

Untouched SKUs listed in `inputs/scope.json` (`untouched_skus`) MUST remain byte-identical. On `delete`, commit `upsert_pim` setting `status="deleted"` and mutable `title`/`color` to `null` at the event's `version` (with `expected_version` equal to the prior live version). On `reinstate`, commit `reinstate_record` with `status="active"` and patched fields at the event's `version`.

## Two-Cutoff Checkpointing

Process Cutoff-1 events from `inputs/events.json`, commit applied updates cleanly at exact ascending `version`, and seal `CP-T1`. At Cutoff 2, read signed `Compliance` roster switches and the Cutoff-2 `EventBus` batch in exact arrival order before committing Cutoff-2 updates. Ignore expired-signer mail requests.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Allowed partial application of non-protected fields when an event payload touched a protected field.
- [SUPERSEDED by v2.0] v1.0: Checked `deleted_tombstone` prior to `stale_version`.
