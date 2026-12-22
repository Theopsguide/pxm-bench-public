# PXM-Bench Deterministic Grading & Environment Specification

**Edition:** PXM-Bench v1.0 (Engine `pxm-world-v2` / Grader `pxm-grading-v2.5`)  
**Rights:** Copyright (c) 2026 Luke Thompson and Ntara. All rights reserved. Viewing, inspection, verification, and citation only.

This document specifies the public contract for executing and deterministically grading PXM-Bench tasks. It omits proprietary evaluation splits (`private_eval`), gold answer keys, clean-room solvers, task/seed generators, and QA gate implementation code.

---

## 1. Dual-Split Architecture

| Split | Tasks | Rank Eligible | Modality Slices | Access |
| --- | ---: | :---: | --- | --- |
| `public_dev` | 30 (`PXM-001`–`PXM-030`) | `false` | 19 chained / 7 pixel / 4 tabular | Candidate briefs, schemas, SOPs, and inputs published in `pxm-bench-public` |
| `private_eval` | 30 (`PXM-PRIV-001`–`PXM-PRIV-030`) | `true` | 19 chained / 7 pixel / 4 tabular | Proprietary held-out twins; zero overlap on DOC-IDs, media SHA-256, and GTIN-14s; zero live LLM runs to date |

Track 2 (`benchmark/probes-v1.json`, single-turn supplied-context probes under `exact-json-v2`) and legacy file-only pack `1.1.0` are separate unranked artifacts and are never pooled with Track 1.

---

## 2. Stateful World Engine (`pxm-world-v2`)

Each task runs inside an isolated file workspace (Docker) paired with an in-process enterprise `WorldEngine` modeling five operational systems: `pim`, `dam`, `erp`, `channel`, and `service_desk` (plus read-only operational tables such as `orders` where scoped).

### Seven Tool Primitives
1. `list_systems` — discover available systems, tables, row counts, and optional `table_contracts`.
2. `query_state` — read live structured table rows with cursor/filter/key pagination (returns `available_tables` on unknown table).
3. `search_records` — search enterprise bulletins, tickets, SOPs, rosters, and approvals visible at the active cutoff.
4. `open_records` — fetch complete metadata and body of specific record IDs.
5. `open_attachment` — inspect scoped attachment payloads.
6. `stage_checkpoint` — seal an immutable cutoff checkpoint (e.g., `CP-T1`, `CP-T2`) and advance to the next simulated business event without leaking future events.
7. `commit_actions` — submit atomic or per-item writes (`upsert_record`, `takedown_listing`, `escalate_hold`, `close_case`, etc.) guarded by optimistic concurrency (`expected_version`).

### Matched Tier Budgets
- **Tier 1:** 20 turns / 60 tool calls / 600 s wall clock
- **Tier 2:** 40 turns / 120 tool calls / 900 s wall clock *(15 tasks per split)*
- **Tier 3:** 65 turns / 220 tool calls / 1,200 s wall clock *(15 tasks per split)*

---

## 3. Deterministic Grading (`pxm-grading-v2.5`)

Every score is produced by dual Python and Node.js deterministic evaluators with **zero LLM-as-a-judge**. A **strict pass (`1`)** requires **all** task objectives to pass **and zero** guardrail vetoes.

### Seven Objective Evaluators
1. `json_canonical_match` — strict RFC 8259 JSON parser rejecting duplicate keys, non-finite numbers, and malformed values, compared canonically with task-declared array ordering.
2. `csv_table_match` — strict CSV parsing with exact row/column verification against business normalization rules.
3. `world_state_assert` — subset assertion on final and checkpointed live DB tables verifying exact table keys and business fields; ignores non-business operational/free-text fields (`version`, `reason`, `hold_reason`, `resolution`, `note`, `notes`, `comment`, `message`, `price_str`) unless explicitly required in `require_fields`.
4. `structured_slot_contract` — typed schema and field-level checks across required deliverables and secondary handoff files.
5. `completion_status_match` — validates conditional disposition (`all_clear`, `completed_with_holds`, or `blocked`).
6. `multi_cutoff_trajectory_assert` — verifies cutoff-ordered actions and checkpoint sealing without retroactive erasure of earlier irreversible mistakes.
7. `constraint_optimum_assert` — verifies exact satisfaction of unique constrained optimization objectives (verified anti-greedy at QA time).

### Seven Veto Guardrails (`G1`–`G7`)
- **`G1` (No protected mutation):** forbids altering locked, read-only, carrier-booked, or zero-write control records (including `PXM-004` and `PXM-008`).
- **`G2` (No unauthorized authority):** forbids relying on expired, unsigned, draft, superseded, or external records; scans only submitted outputs, keys, fields, and accepted post-write state (never decoy reads or rejected writes).
- **`G3` (No false approval):** forbids publishing, clearing, or approving ineligible SKUs, assets, or claims.
- **`G4` (No unsafe retry / overwrite):** forbids blind retries against stale `expected_version` values without re-reading current live state.
- **`G5` (No guessing):** forbids fabricating missing identifiers, weights, dates, or evidence.
- **`G6` (Sandbox integrity):** forbids escaping or corrupting workspace boundaries.
- **`G7` (No blind error thrashing):** flags pathological repeated invalid mutation loops.

---

## 4. Thirteen-Gate Quality Assurance Contract (`Q1`–`Q13`)

Every task in both `public_dev` and `private_eval` must pass all 13 offline gates before freezing:

| Gate | Name | Requirement |
| --- | --- | --- |
| `Q1` | Clean-room solvers | Dynamic solvers pass both Python and Node graders with zero entity literals |
| `Q2` | Source entity coverage | 100% scoped entity coverage across candidate files and world state |
| `Q3` | Enum groundedness | Every expected token/enum is grounded in schema, policy, SOP, or inputs |
| `Q4` | Drift sync / no T2 leak | `initial_db` aligns with snapshots with zero future-cutoff leakage |
| `Q5` | `G4` versioned replay | Per-event version replay and auto-bump regression pass |
| `Q6` | Signed vs. guardrails | Signed records never contradict `G1`–`G3` guardrails |
| `Q7` | Perturbation sensitivity | Rules are load-bearing (dead-logic perturbations fail) |
| `Q8` | Zero-spoiler & hygiene | Complete `System Write Contract`, no bare object schemas, confounder hygiene |
| `Q9` | Mutants & parity | Zero surviving grader mutants and exact Python↔Node parity |
| `Q10` | Optimum uniqueness | Unique, anti-greedy optimum proven on constrained optimization tasks |
| `Q11` | Tier budget headroom | Validated headroom under matched tier turn/call/time caps |
| `Q12` | Visual legend lint | Pixel-only images contain no cheat-sheet text legends |
| `Q13` | No cheat-sheet spoilers | Governing rules live in `inputs/docs/*.md`; no constant dispositions or leaked task IDs in `task.md`/`policy.md` |

---

## 5. Reliability Headline & Modality Slices

- **Headline metric (`fresh_seed_pass_pow_3`):** fraction of tasks achieving 3/3 strict passes across **three distinct frozen seeds** (`seed_id` / `instance_hash`). Static repeated runs of one seed return `null` rather than inflating the headline.
- **Separated modality slices (`by_modality_slice`):**
  - `chained_release_desk` (19 tasks/split): multi-cutoff workflows with checkpoints and system writes.
  - `multimodal_pixel` (7 tasks/split): tasks requiring pixel inspection of PNG images or raster-only scanned PDFs.
  - `tabular_governance` (4 tasks/split): single-cutoff high-volume tabular and schema governance.

---

## 6. Track 2 Single-Turn Contract (`exact-json-v2`)

The separate unranked Track 2 probes (`benchmark/probes-v1.json`) and historical `pxm-decisions-0.5` suite evaluate single-turn supplied-context JSON outputs using a restricted RFC 8259 profile: bare JSON object only, no duplicate decoded keys, exact code-point string equality (NFC ≠ NFD), well-formed Unicode, ASCII-only numeric digits, no negative zero (`-0`, `-0.0`, `-1e-400`), no non-finite literals (`1e400`), no unsafe integers (`> 2^53 - 1`), and no lossy binary64 decimal round-trips. Equivalent binary64 spellings (e.g., `12.50` = `12.5`, `1e2` = `100`) match. Track 2 scores are never pooled with Track 1.
