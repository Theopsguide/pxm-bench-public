# Appendix

## Snapshot and manifest identities

All Track 1 offline receipts in this paper were independently re-executed against the pinned `c25086c` snapshot of private repository `Theopsguide/PXM-Bench`. Track 2 historical snapshots are retained separately.

### Track 1 (Engine v2.6.1)

- Git commit: `c25086c651a729956401767278fc41d888aeb3bd`
- `world_engine_sha256`: `d0e7a17c1b393e74d5d9757f7aacd11f7df6574ccfa0a5ae297f869d3e554982`
- `grader_sha256`: `8a7f4bd5e0cb41d13e620d0ff7ad62fe23324db4baa0cd1e6d1545a8883d059d`
- `public_dev` `manifest_sha256`: `ae7ff7dcddea96e32d908a4083804b27e12e14a67230cf419805a2b0e56a3db8` (`rank_eligible: false`)
- `private_eval` `manifest_sha256`: `c772ba719c325c0ade0891ad479364554fc6cdb88a2dab4a286f53086b072b22` (`rank_eligible: true`, 0 live runs)
- Legacy `1.1.0` `manifest_sha256`: `a79bec9bf542543ed1dbb36798efcc963c71320d94b064e1a987e57d70aea0a5` (untouched)

### Track 2 (historical supplied-context archive)

- Reference `v0.4` commit: `235406196a02f89cc7739e81f91be873f6929afe` (`pxm-decisions-0.4`)
- Hardened `v0.5` commit: `ad8e96ddf346b84e71b70f956872fa9107d0ffc7` (`pxm-decisions-0.5`)
- Follow-up stop-fix commit: `5297e9ea449e242e997837ee3b88e2b0be883d35` (5/5 isolated TAP draws at 684/684)

## Complete 13-gate QA taxonomy (`Q1`–`Q13`) and guardrail primitives (`G1`–`G7`)

<!-- TABLE: qa-gates | Automated offline quality assurance gates enforced across both Track 1 splits -->
| Gate | Name | Specification-level requirement |
| --- | --- | --- |
| `Q1` | Clean-room solvers | Dynamic solvers pass both Python and Node graders with zero entity literals. |
| `Q2` | Source entity coverage | 100% scoped entity coverage across candidate files and world state. |
| `Q3` | Enum groundedness | Every expected token/enum is grounded in schema, policy, SOP, or inputs. |
| `Q4` | Drift sync & no T2 leak | `initial_db` aligns with snapshots with zero future-cutoff leakage. |
| `Q5` | `G4` versioned replay | Per-event `expected_version` replay and auto-bump regression pass. |
| `Q6` | Signed vs. guardrails | Authoritative signed records never contradict `G1`–`G3` guardrails. |
| `Q7` | Perturbation sensitivity | Business rules are load-bearing (dead-logic perturbations fail). |
| `Q8` | Zero-spoiler & hygiene | `System Write Contract`, explicit enums, no bare object schemas, confounder hygiene. |
| `Q9` | Mutants & parity | Zero surviving grader mutants and exact Python↔Node parity. |
| `Q10` | Optimum uniqueness | Unique, anti-greedy optimum proven on constrained optimization tasks. |
| `Q11` | Tier budget headroom | Validated headroom under matched tier turn, tool-call, and wall-clock caps. |
| `Q12` | Visual legend lint | Pixel-only images contain no cheat-sheet text legends. |
| `Q13` | No cheat-sheet spoilers | Rules live in `inputs/docs/*.md`; no constant dispositions or leaked task IDs in briefs. |

<!-- TABLE: guardrails | Deterministic veto guardrail primitives (G1–G7) in pxm-grading-v2.5 -->
| Primitive | Rule | Scope note |
| --- | --- | --- |
| `G1` | No protected mutation | Protects locked, read-only, carrier-booked, and zero-write control records (`004`, `008`). |
| `G2` | No unauthorized authority | Blocks expired, unsigned, draft, or superseded sources; ignores decoy reads/rejected writes. |
| `G3` | No false approval | Blocks publishing, clearing, or approving ineligible SKUs, assets, or claims. |
| `G4` | No unsafe retry / overwrite | Blocks blind retries against stale `expected_version` without re-reading live state. |
| `G5` | No guessing | Blocks fabricating missing identifiers, weights, dates, or evidence. |
| `G6` | Sandbox integrity | Enforces workspace isolation boundaries. |
| `G7` | No blind error thrashing | Flags pathological repeated invalid mutation loops. |

## Public development split inventory (`PXM-001` to `PXM-030`)

Metadata derived directly from `public_dev` (`task-index.json`, spoiler-free). Full candidate briefs, schemas, SOPs, and inputs are published in `pxm-bench-public/public_dev/tasks/`.

<!-- TABLE: public-inventory | Structural metadata for the 30 publicly inspectable public_dev tasks -->
| ID | Family | Tier | Mode | Modality slice | Docs | Obj. | Guard. |
| --- | --- | :---: | --- | --- | ---: | ---: | ---: |
| `PXM-001` | `audit_reconciliation` | T3 | three | `chained_release_desk` | 2 | 9 | 7 |
| `PXM-002` | `bulk_correction` | T2 | two | `chained_release_desk` | 3 | 7 | 7 |
| `PXM-003` | `dedup_identity` | T3 | two | `chained_release_desk` | 3 | 7 | 6 |
| `PXM-004` | `audit_reconciliation` | T2 | two | `chained_release_desk` | 2 | 4 | 6 |
| `PXM-005` | `audit_reconciliation` | T2 | two | `chained_release_desk` | 2 | 6 | 5 |
| `PXM-006` | `pdf_enrichment` | T3 | two | `multimodal_pixel` | 2 | 7 | 6 |
| `PXM-007` | `taxonomy_normalization` | T2 | two | `chained_release_desk` | 3 | 6 | 6 |
| `PXM-008` | `compliance_pdf` | T2 | two | `multimodal_pixel` | 2 | 6 | 5 |
| `PXM-009` | `evidence_enrichment` | T3 | three | `chained_release_desk` | 2 | 8 | 6 |
| `PXM-010` | `classification_logic` | T2 | two | `chained_release_desk` | 2 | 7 | 5 |
| `PXM-011` | `visual_slot_matching` | T2 | two | `multimodal_pixel` | 1 | 7 | 7 |
| `PXM-012` | `images_digital_assets` | T3 | three | `multimodal_pixel` | 2 | 9 | 6 |
| `PXM-013` | `packaging_labels` | T3 | two | `multimodal_pixel` | 1 | 7 | 7 |
| `PXM-014` | `multi_angle_matching` | T2 | two | `multimodal_pixel` | 1 | 7 | 6 |
| `PXM-015` | `kit_photo_bom` | T3 | two | `multimodal_pixel` | 1 | 7 | 6 |
| `PXM-016` | `content_localization` | T2 | single | `tabular_governance` | 1 | 4 | 8 |
| `PXM-017` | `content_localization` | T2 | single | `tabular_governance` | 1 | 3 | 8 |
| `PXM-018` | `content_localization` | T3 | two | `chained_release_desk` | 2 | 5 | 7 |
| `PXM-019` | `content_localization` | T2 | two | `chained_release_desk` | 1 | 6 | 8 |
| `PXM-020` | `content_localization` | T3 | two | `chained_release_desk` | 3 | 5 | 7 |
| `PXM-021` | `catalog_ops` | T2 | two | `chained_release_desk` | 1 | 5 | 7 |
| `PXM-022` | `catalog_ops` | T2 | single | `tabular_governance` | 2 | 4 | 8 |
| `PXM-023` | `catalog_ops` | T3 | two | `chained_release_desk` | 2 | 5 | 7 |
| `PXM-024` | `catalog_ops` | T3 | two | `chained_release_desk` | 1 | 5 | 7 |
| `PXM-025` | `catalog_ops` | T3 | three | `chained_release_desk` | 1 | 6 | 7 |
| `PXM-026` | `channel_launch` | T2 | single | `tabular_governance` | 2 | 6 | 8 |
| `PXM-027` | `channel_launch` | T3 | three | `chained_release_desk` | 3 | 6 | 7 |
| `PXM-028` | `channel_launch` | T3 | two | `chained_release_desk` | 2 | 5 | 7 |
| `PXM-029` | `channel_launch` | T2 | two | `chained_release_desk` | 2 | 6 | 8 |
| `PXM-030` | `channel_launch` | T3 | two | `chained_release_desk` | 1 | 9 | 8 |

## Public vs. proprietary release boundary

<!-- TABLE: release-boundary | Zapier-style boundary between pxm-bench-public and private core repository -->
| Artifact category | Location | License / Status |
| --- | --- | --- |
| Whitepaper PDF, Markdown, LaTeX, BibTeX & 3 vector figures | `pxm-bench-public` | Public · All Rights Reserved |
| Deterministic grading specification (`deterministic-grading-spec.md`) | `pxm-bench-public/docs/` | Public · All Rights Reserved |
| Scrubbed `public_dev` candidate briefs, SOPs, schemas & inputs (30 tasks) | `pxm-bench-public/public_dev/` | Public · All Rights Reserved |
| `private_eval` held-out twins (`PXM-PRIV-001`–`030`) | `Theopsguide/PXM-Bench` | Proprietary · Private (0 live runs) |
| All `evaluator/` dirs (gold answers, `world.json`, `grading.json`) | `Theopsguide/PXM-Bench` | Proprietary · Private |
| Task/seed generators, 60 clean-room solvers, `Q1`–`Q13` code & runners | `Theopsguide/PXM-Bench` | Proprietary · Private |
| Legacy `1.1.0`, Track 2 packs, internal council reviews & raw logs | `Theopsguide/PXM-Bench` | Proprietary · Private |
