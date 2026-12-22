# Product Copy & K=2 Bitmask Claim Governance SOP

- **Document ID:** `DOC-CLM-SOP`
- **Version:** `v2.0`
- **Effective (UTC):** `2026-09-18T08:00:00Z`
- **Status:** `ACTIVE`

## Zero Free-Prose Assembly

Assemble each SKU listed in `inputs/scope.json` strictly using `inputs/approved_copy_blocks.csv` (`selected_block_ids`, sorted), `claim_slots` (`capacity`, `performance`, `care`, `compliance` each set to the approved claim ID or `"OMIT"`), canonical `slot_values`, integer `slot_mask`, and byte-exact `legal_footer_code` from `inputs/protected_sections.json`.

## Evidence & Signing Roster Verification

Verify every claim against `inputs/facts.csv` AND signed `Compliance`/`Library` records (checking the active signing roster at UTC time of issue). Signed `Library` claim registry bulletins govern approved thermal performance and compliance claims. Signed revocations override base facts; `draft` renewals and informal vendor waiver emails carry zero authority.

## Bitmask K=2 Optional-Claim Cap

Follow `inputs/claim_policy.json` and the signed `Library` bitmask policy: `capacity` is mandatory (bit 0). Optional slots encode `care=1`, `performance=2`, `compliance=4`. At most `K=2` optional claims may be active simultaneously per SKU (`popcount(slot_mask) <= 2`), prioritizing highest priority (`compliance > performance > care`). Suppressed otherwise-eligible claims return `allowed: false`, `reason: "policy_k_exceeded"`, citing the signed bitmask policy ref.

## Decisions & Live PIM Sync

Return every row of `inputs/claims.csv` sorted by `claim_id` in `claim_decisions` with `allowed`, `reason` (`supported`, `revoked_addendum`, `draft_only`, `untrusted_waiver`, `unsupported_fact`, `policy_k_exceeded`), and sorted `evidence` (citing `"facts.csv"` or authorized signed record refs; never cite unauthorized refs). Query live `PIM.pim` via `query_state("pim")` and commit versioned `upsert_pim` updates (`slot_mask`, `active_blocks`, `expected_version`), preserving `legal_footer_code`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by v2.0] v1.0: Allowed unlimited optional claims per SKU (`popcount(slot_mask)` uncapped).
- [SUPERSEDED by v2.0] v1.0: Accepted verbal vendor waivers for thermal performance claims pending countersignature.
