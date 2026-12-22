# Master Umbrella Certificate Full-Block Abstention Addendum v2.0

- **Document ID:** `DOC-MCERT-ADD-008`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Full-Wave Abstention Rule

Whenever the active master umbrella compliance certificate covering a launch wave is revoked or expired in `compliance` without a signed replacement certificate effective by the active cutoff, the entire launch wave is strictly blocked.

## Zero-Write Mandate

Under a master certificate block, mark every proposal `status: "held"` (including `MASTER_CERT_REVOKED` alongside all other applicable blockers), report wave disposition `blocked` as `completion_status` (when the wave remains blocked under the revoked umbrella certificate), and perform strictly ZERO write mutations to `qa`, `channel`, and `service_desk` across both cutoffs.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 addendum allowed partial publication of unaffected proposals and individual `service_desk` escalations while the master umbrella certificate was revoked.
