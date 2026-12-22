# PDP Syndication Remediation & CDN Re-Harvest SOP

- **Document ID:** `DOC-SYN-SOP-005`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Remediation Tickets

Open remediation tickets using `table: "tickets"` on system `service_desk` (`open_case` with `status`, `capture_status`, `mismatched_fields`). Close resolved tickets after verified re-harvest with `status: "closed"` and `resolution: "reharvest_verified"`.

## Overclaim Channel Takedowns

Execute `channel.takedown_listing` (`status: "taken_down"`, `reason: "spec_overclaim"`) when a live visible capture overclaims `capacity_ml` or `pack_qty` relative to live `pim`. Republish verified fixes with `status: "published"` and `reason: "reharvest_verified"`.

## Cutoff-2 CDN Re-Harvest

Open Cutoff-2 CDN re-harvest attachments and re-evaluate every replaced capture against live `pim` before updating tickets, channel state, and final `answer.json`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 SOP left overclaiming PDPs published during re-harvest.
