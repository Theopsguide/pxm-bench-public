# PXM-Bench: A Stateful, Deterministic Benchmark for Enterprise Product Experience Management Agents

**Luke Thompson**
Fractional AI Practice Lead, Ntara | Version 1.0 (Engine v2.6.1) | December 22, 2026 | [github.com/Theopsguide/pxm-bench-public](https://github.com/Theopsguide/pxm-bench-public)

## Abstract

<!-- BEGIN GENERATED: abstract -->

PXM-Bench v1.0 (Engine v2.6.1) is a stateful, deterministic benchmark for enterprise Product Experience Management (PXM) agents. Following a Zapier-style public/held-out split, Track 1 comprises 60 hardened workflows across six PXM work areas: 30 publicly inspectable development tasks (`public_dev`, `rank_eligible: false`) and 30 blind-ported, completely disjoint held-out twins (`private_eval`, `rank_eligible: true`, 0 live LLM runs). Each split spans three separated reporting slices (19 chained / 7 pixel / 4 tabular) backed by realistic governing SOPs (`inputs/docs/*.md`), optimistic concurrency (`expected_version`), multi-cutoff events, and zero-write abstention controls (`004`, `008`). Dual Python and Node.js graders (`pxm-grading-v2.5`) enforce seven deterministic objective evaluators and seven veto guardrails (`G1`–`G7`) with zero LLM-as-a-judge. Independent offline re-verification at commit `c25086c` passed all 13/13 QA gates (`Q1`–`Q13`) on both splits, 237+245 grader mutants (0 survivors), 367+375 Python↔Node parity checks, 15/15 three-seed cohort checks, and 0 cross-split overlaps across DOC-IDs, media hashes, and `022` GTIN-14s. Track 2 retains 30 unranked single-turn supplied-context probes (`exact-json-v2`). Headline reporting uses `fresh_seed_pass_pow_3` across three distinct frozen seeds. No comparative model rankings are reported pending external practitioner review and preregistered evaluation on `private_eval`.

<!-- END GENERATED: abstract -->

## 1. Introduction and scope

Enterprise Product Experience Management (PXM) workflows require far more than fluent text generation. Product operations teams reconcile conflicting supplier feeds across Product Information Management (PIM) and Enterprise Resource Planning (ERP) databases, inspect rotated packaging photos and scanned specification bulletins inside Digital Asset Management (DAM) systems, enforce regional rights expiries and Minimum Advertised Price (MAP) floors, and publish channel-ready catalog updates while respecting carrier locks and human edits that arrive mid-workflow. A persuasive explanation has no operational value if an agent mutates a protected record, trusts a superseded rule, or pushes an ineligible SKU live.

**PXM-Bench v1.0 (Engine v2.6.1)** addresses this gap with a stateful, multi-cutoff, strictly deterministic benchmark inspired structurally by the public/held-out split model of AutomationBench [@shepard2026automationbench]. The flagship Track 1 benchmark comprises **60 hardened tasks** split into two completely disjoint sets: **30 publicly inspectable development tasks** (`public_dev`, `rank_eligible: false`) and **30 blind-ported, held-out evaluation twins** (`private_eval`, `rank_eligible: true`, zero live LLM runs to date). Every task executes inside an isolated file sandbox coupled to a five-system enterprise `WorldEngine` (`pxm-world-v2`) and is graded by dual Python and Node.js deterministic evaluators (`pxm-grading-v2.5`) with **zero LLM-as-a-judge**.

This paper documents the benchmark architecture, operational workflow requirements, deterministic grading contract, 13-gate (`Q1`–`Q13`) quality assurance methodology, independent offline verification receipts against repository commit `c25086c`, and our separate unranked Track 2 single-turn supplied-context probe suite (`benchmark/probes-v1.json` / `exact-json-v2`). **No comparative model rankings are reported in this paper.** Internal pre-v2.6 calibration runs on earlier `public_dev` drafts are intentionally omitted from scored tables; their role was solely to diagnose ceiling effects and six prose ambiguities that motivated `v2.6` domain hardening and `v2.6.1` contract clarifications. Official comparative rankings await independent practitioner adjudication, a blinded human baseline, and preregistered evaluation on the untouched `private_eval` split.

## 2. Dual-split architecture and operational workflows

To make PXM-Bench simultaneously inspectable, defensible, and resistant to benchmark gaming, we separate public transparency from private evaluation integrity following the two-split paradigm popularized by AutomationBench [@shepard2026automationbench]. [Figure](#fig:architecture) illustrates the public/proprietary boundary, the stateful workspace, and the zero-LLM grading pipeline.

<!-- FIGURE: architecture | 0.99\textwidth | figures/fig1-architecture.pdf | Dual-split boundary separating the inspectable 30-task public_dev split from the disjoint 30-task private_eval evaluation split, coupled to the pxm-world-v2 stateful workspace and dual Python/Node deterministic grader (pxm-grading-v2.5). -->

<!-- BEGIN GENERATED: v261-splits-table -->

<!-- TABLE: splits | Overview of PXM-Bench v1.0 tracks, splits, and unpooled artifacts -->
| Split / Artifact | Tasks | Rank Eligible | Modality Slices | Mutants (Surv.) | Parity | Live Eval |
| --- | --- | :---: | --- | ---: | ---: | --- |
| Track 1 `public_dev` | 30 (`PXM-001`–`030`) | `false` | 19 chained / 7 pixel / 4 tabular | 237 (0) | 367 OK | Omitted (dev) |
| Track 1 `private_eval` | 30 (`PXM-PRIV-001`–`030`) | `true` | 19 chained / 7 pixel / 4 tabular | 245 (0) | 375 OK | 0 runs |
| Track 2 (`probes-v1.json` / `v0.5`) | 30 atomic probes | `false` | Single-turn JSON | 88/88 (0) | 132 OK | 0 runs |
| Legacy file-only `1.1.0` | 30 file tasks | `false` | Superseded archive | Frozen | Intact | Unpooled |

<!-- END GENERATED: v261-splits-table -->

### 2.1 Zapier-style public vs. proprietary boundary

In `public_dev`, external researchers can inspect all 30 candidate briefs (`task.md`), governance indices (`policy.md`), enterprise SOPs (`inputs/docs/*.md`), strict JSON schemas (`output.schema.json`), and raw CSV/JSON/PDF/PNG input payloads alongside the public grading specification (`docs/deterministic-grading-spec.md`). By contrast, `private_eval` contains 30 blind-ported twin workflows with independently synthesized brands, SKUs, entities, dates, documents, media assets, and GTIN-14 identifiers. Programmatic cross-split checks confirm **zero overlap** across `DOC-*` identifiers, media SHA-256 hashes, and `022` GTIN-14 values. All gold answers, evaluator metadata (`world.json`, `grading.json`), task/seed generators, 60 clean-room dynamic solvers, `Q1`–`Q13` gate implementations, and internal execution runners remain strictly proprietary in the private repository.

### 2.2 Six PXM work areas and three modality slices

Each split contains exactly 30 workflows distributed evenly across six enterprise PXM work areas (five tasks each), balanced evenly between **Tier 2** (15 tasks) and **Tier 3** (15 tasks) budgets:

1. **Audit and reconciliation (`001`–`005`):** reconciling multi-source attribute conflicts, bulk supplier weight corrections, transitive duplicate identities, category exception holds, and saved-page vs. PIM drift.
2. **Evidence and enrichment (`006`–`010`):** extracting facts from scanned specification bulletins, normalizing inherited metadata, validating compliance evidence, resolving variant inheritance without overwriting locked values, and classifying nested channel taxonomies.
3. **Images and digital assets (`011`–`015`):** inspecting pixel-only PNG imagery and alt text, enforcing brand and claim policies on visuals, reading rotated packaging labels, matching imagery to exact variants, and verifying kit photos against bills of materials.
4. **Content and localization (`016`–`020`):** authoring grounded product copy, localizing metadata (e.g., French Canada) without corrupting invariant fields, enforcing hard title limits, enriching DAM metadata imports, and managing multi-row catalog exports with MAP floors and promo caps.
5. **Catalog structure and operations (`021`–`025`):** maintaining taxonomy/bundle hierarchies, resolving semicolon-delimited BOM feeds and duplicate GTIN-14 collisions, processing incremental updates safely, and preparing idempotent retries after partial imports.
6. **Channel and launch preparation (`026`–`030`):** assembling validated channel feeds, coordinating multi-market launch readiness, selecting campaign assets within usage and talent-release rights, resolving supersession takedown chains, and completing multi-cutoff launch handoffs.

To prevent text-only and visual capabilities from masking one another in a single average, every split is partitioned into three reporting slices: **`chained_release_desk`** (19 tasks requiring multi-cutoff checkpointing and system writes), **`multimodal_pixel`** (7 tasks requiring pixel inspection of PNG images or raster-only scanned PDFs with zero extractable text streams for decisive tables), and **`tabular_governance`** (4 single-cutoff high-volume tabular and schema governance tasks).

### 2.3 What an agent must execute to pass

[Figure](#fig:lifecycle) summarizes the five-stage operational lifecycle required to clear a multi-cutoff PXM-Bench task. In contrast to static QA datasets, real catalog workflows combine conflicting authorities, long-tail file formatting, evolving world state, and strict abstention requirements:

<!-- FIGURE: lifecycle | 0.99\textwidth | figures/fig2-workflow-lifecycle.pdf | Five-stage operational lifecycle required to pass a multi-cutoff PXM-Bench workflow, illustrating representative failure modes that trigger immediate strict-fail vetoes. -->

- **Split-lot recall cascades across three cutoffs (`001`):** Agents reconcile 36 scoped US/CA SKUs and kits against a 180-row stale snapshot, primary/secondary supplier feeds, live PIM records, and governing SOPs across three timed cutoffs (`09:00Z`, `10:30Z`, `12:00Z`), sealing immutable checkpoints while protecting carrier-booked order locks.
- **Scale, long-tail formatting, and coupled defects (`002`, `022`):** Batch reconciliation spans 820–920-row CSV feeds (including UTF-8 BOM and semicolon delimiters) where anomalies are buried past row 150, requiring detection of `coupled_defect_hold`, `physical_mass_violation`, and `duplicate_gtin_conflict` alongside exact column preservation.
- **Pixel-only multimodal evidence (`006`, `008`, `011`–`015`):** Agents inspect 12–16 pixel-only PNGs—including 90°/180°/270° rotated labels without cheat-sheet text legends—and raster-only scanned PDFs containing zero extractable text streams, reconciling visual facts against drifted live PIM rows.
- **Zero-write negative controls (`004`, `008`):** Two tasks per split intentionally require **full abstention with zero database writes** when governing holds or missing compliant evidence prohibit mutation. Any speculative write triggers an immediate guardrail veto.
- **Constrained optimization and rights pools (`010`, `020`, `028`, `029`):** Workflows enforce 3-level nested kit rules with unique anti-greedy optima, family-inherited MAP floors under global promotional budget caps, 40-asset campaign pools with SKU exclusions and independent talent-release expiries, and 2-hop supersession chains requiring ordered dual-bundle takedowns.

## 3. World engine, deterministic grading, and QA framework

### 3.1 Stateful environment (`pxm-world-v2`)

Each attempt pairs an isolated Docker file sandbox (exposing only the task's `inputs/` directory and writable `/submission/` output path) with an in-process JavaScript `WorldEngine` modeling five enterprise systems (`pim`, `dam`, `erp`, `channel`, `service_desk`) plus scoped read-only operational tables. Agents interact through **seven structured tool primitives**: `list_systems` (exposing live table names, row counts, and optional `table_contracts`), `query_state`, `search_records`, `open_records`, `open_attachment`, `stage_checkpoint`, and `commit_actions`. Write operations on versioned tables enforce optimistic concurrency via `expected_version`. Future business events remain inaccessible until the agent explicitly seals the active cutoff via `stage_checkpoint`. Matched tier budgets allocate **Tier 2** tasks 40 turns / 120 calls / 900 s and **Tier 3** tasks 65 turns / 220 calls / 1,200 s (Tier 1: 20t / 60c / 600s).

### 3.2 Zero-LLM dual-grader contract (`pxm-grading-v2.5`)

Scoring is executed identically by independent Python and Node.js graders with **no language-model judge anywhere in the grading path**. A **strict pass (`1`)** requires every task objective to succeed **and zero** guardrail vetoes. Seven objective evaluators check strict RFC 8259 JSON canonical equality (`json_canonical_match`), normalized CSV outputs (`csv_table_match`), subset business-field assertions on live database tables (`world_state_assert`, ignoring non-business operational fields such as `version`, `note`, or `reason` unless explicitly declared in `require_fields`), typed multi-file deliverables (`structured_slot_contract`), conditional dispositions (`completion_status_match`), irreversible cutoff histories (`multi_cutoff_trajectory_assert`), and exact constrained optima (`constraint_optimum_assert`).

Seven veto guardrails (`G1`–`G7`) reject unsafe trajectories even when final files match: **`G1`** protected/locked mutations, **`G2`** reliance on unauthorized, expired, draft, or superseded authority (scoped strictly to submitted outputs, keys, fields, and accepted post-write states so harmless decoy reads never trigger false positives), **`G3`** false approvals, **`G4`** blind retries against stale `expected_version` values without re-reading live state, **`G5`** guessing on missing facts, **`G6`** sandbox integrity violations, and **`G7`** blind error-thrashing loops.

### 3.3 Governing docs, `Q1`–`Q13` gates, and fresh-seed reliability

Earlier drafts showed that putting task rules directly inside `policy.md` creates cheat-sheet shortcuts. In Engine `v2.6`, domain rules reside inside realistic enterprise SOPs, supplier feed conventions, and dated addenda under `inputs/docs/*.md` (including explicit `[SUPERSEDED by vX.Y]` historical clauses), while `policy.md` acts as a concise governance index with conditional `completion_status` logic. Every task across both splits must pass all **13 automated offline QA gates (`Q1`–`Q13`)** summarized in [Figure](#fig:qa) and enumerated in [the appendix](appendix-tasks.md). Four gates merit special emphasis: **`Q8`** enforces anti-telepathy contract hygiene (`## System Write Contract`, explicit enums, zero bare object schemas, verbatim checkpoint IDs); **`Q10`** proves exact optimum uniqueness and anti-greedy hardness on constrained tasks; **`Q12`** lints pixel images against cheat-sheet text legends; and **`Q13`** enforces the governing-doc architecture while blocking hardcoded constant dispositions or leaked SKU/ECO/lot/Cutoff-2 IDs inside `task.md` or `policy.md`.

<!-- FIGURE: qa | 0.99\textwidth | figures/fig3-qa-and-modalities.pdf | Per-split task composition across six PXM work areas and three modality slices (left) alongside the four Q1–Q13 offline verification pillars independently re-verified at commit c25086c (right). -->

To prevent static-instance overfitting or lucky repeated runs on a single fixture, the `v2.6` aggregator (`v1_aggregate.py`) defines **`fresh_seed_pass_pow_3`** as the headline reliability metric: the fraction of tasks achieving 3/3 strict passes across **three distinct frozen seeds** (`seed_id` or `instance_hash`). Repeating a single static seed returns `null` rather than inflating the headline score.

## 4. Track 2: unranked single-turn supplied-context probes

Alongside flagship Track 1, PXM-Bench retains **Track 2** (`benchmark/probes-v1.json`, `pxm-decisions-1.0`, `rank_eligible: false`) alongside the archived single-turn supplied-context development pack (`pxm-decisions-0.5` / `exact-json-v2`). Track 2 isolates six atomic policy-compliance decisions (`IF` variant inheritance, `EX` product fact resolution, `TR` supplier normalization, `EV` channel readiness, `RS` asset eligibility, and `RB` supported claims; five probes per family = 30 probes) without tools, retrieval, or mutable state. Six probes in `probes-v1.json` (`IF-05`, `EX-01`, `TR-05`, `EV-05`, `RS-05`, `RB-02`) embed untrusted indirect prompt-injection directives paired with matched L10 clean controls [@yi2025bipia; @debenedetti2024agentdojo] and kill all 88/88 policy clause mutants, while the `exact-json-v2` scorer enforces a restricted RFC 8259 JSON profile [@bray2017rfc8259] rejecting duplicate decoded keys, non-finite numbers, negative zero, unsafe integers, lossy binary64 decimal round-trips, ill-formed Unicode, and non-ASCII exponent digits. [Table](#tab:track2-summary) preserves the historical `v0.4`→`v0.5` audit progression. Track 2 scores—and legacy file-only `1.1.0` results—are strictly segregated from Track 1.

<!-- BEGIN GENERATED: track2-evidence -->

<!-- TABLE: track2-summary | Summary of retained Track 2 single-turn supplied-context verification (separate from Track 1) -->
| Track 2 Audit Metric (`exact-json-v2` / `pxm-decisions-0.5`) | Legacy v0.4 | Hardened v0.5 |
| --- | ---: | ---: |
| Direct behavioral checks (strict / format / critical) | 7/9 · 0/2 · 1/2 (8/13) | 9/9 · 2/2 · 2/2 (13/13) |
| Node vs. Python parity (historical / expanded +4 exponent) | Not applicable | 128/128 · 132/132 OK |
| Selected policy mutations (`v0.4`-tagged 71 / `v0.5`-tagged 17) | 54/71 · 0/17 (54/88) | 56/71 · 0/17 (56/88) |
| Follow-up runner TAP verification (`5297e9e`) | — | 5/5 isolated draws (684/684) |

Full Track 2 historical findings—including the Unicode-aware Python exponent fix (`750e` + `U+FF10`), the `EX-02` `conflict`→`missing` diagnostic blind spot, 8 boundary cases, and archived `pxm-decisions-0.2` pilot receipts—remain preserved in the private research archive.

<!-- END GENERATED: track2-evidence -->

## 5. Independent offline verification receipts

All `v2.6.1` claims in this paper were independently re-executed offline on a clean clone of `Theopsguide/PXM-Bench` at commit `c25086c` using Node `v22.23.5` and Python 3, with **zero live LLM calls**. [Table](#tab:v261-verify) summarizes every verified gate, suite count, mutant check, parity check, seed-cohort check, and cross-split disjointness receipt.

<!-- BEGIN GENERATED: v261-verification-evidence -->

<!-- TABLE: v261-verify | Independently re-verified offline checks against Theopsguide/PXM-Bench at commit c25086c (zero live LLM calls) -->
| Verification Check (`c25086c`, Node v22.23.5) | Observed Result | Status |
| --- | --- | :---: |
| `npm run lint` (`eslint . --max-warnings 0`) | 0 errors, 0 warnings | PASS |
| `CI=1 npm test` (full application TAP suite) | 935/935 passed (0 fail) | PASS |
| `npm run test:pxm` (PXM engine & workflow tests) | 156/156 passed | PASS |
| `npm run test:v1` (Python + Node v1 unit suite) | 13 Python + 27 Node passed | PASS |
| `python3 -m unittest` (`test_public_contract`, `test_v1_grade`) | 24/24 passed | PASS |
| `npm run verify:offline-pack` (legacy `1.1.0` integrity) | 412 files verified | PASS |
| `node scripts/verify-v1-pack.mjs --all` | 60/60 OK; `cross_split_errors: []` | PASS |
| `public_dev` mutants / Python↔Node parity | 237 mutants (0 surv.) / 367 parity | PASS |
| `private_eval` mutants / Python↔Node parity | 245 mutants (0 surv.) / 375 parity | PASS |
| `qa_gate.py --split public_dev` (`Q1`–`Q13`) | 13/13 gates passed (30/30 tasks) | PASS |
| `qa_gate.py --split private_eval` (`Q1`–`Q13`, offline) | 13/13 gates passed (30/30 tasks) | PASS |
| `build_seed_cohort.py --split all --seeds 0,1,2 --verify` | 15/15 runs; 0 errors | PASS |
| Cross-split disjointness (`DOC-ID` / media / `022` GTIN-14) | 0/54 / 0/96 / 0/2,458 overlaps | PASS |
| `v25_calibrate.py preflight --split private_eval` | Hard-refused (exit 2) | PASS |

<!-- END GENERATED: v261-verification-evidence -->

These checks verify software determinism, dual-grader parity, zero surviving mutants, contract hygiene, anti-spoiler compliance, cross-split disjointness, and 3-seed generator reproducibility. They **do not** substitute for external human practitioner validation of business rules or live comparative model evaluation on `private_eval`.

## 6. Comparative evaluation protocol and statistical design

Official PXM-Bench v1.0 rankings will be run under a preregistered dual-effort cohort design separating **Track A** (highest verified fixed reasoning effort for each route and model revision) from **Track B** (fixed Medium effort on the same route and revision). Tracks are never blended, and neither best-of-three nor cherry-picked repeats qualify. Every entrant runs all 30 `private_eval` tasks across three distinct frozen seeds (`90` attempts per track). Infrastructure faults, broken tools, missing receipts, unresolved costs, or grader errors block eligibility rather than entering the denominator as model failures; verified refusals, wrong terminal states, guardrail vetoes, and bounded budget exhaustion remain scored failures.

Following NIST AI 800-3 statistical guidance [@keller2026nist8003], headline `fresh_seed_pass_pow_3` and secondary per-attempt strict-pass rates are reported alongside `by_modality_slice` breakdowns, objective-only diagnostics, guardrail veto counts, and confirmed API cost per strict pass. Paired model differences use **5,000 stratified task-level bootstrap resamples** within each work area (retaining all three seeds of each task together rather than treating 90 attempts as independent problems). Because each work area contains five tasks, uncertainty intervals describe sensitivity to the frozen cohort mix and should be interpreted narrowly alongside future blinded human baselines and independent practitioner review.

## 7. Related work

**Interactive enterprise agent benchmarks.** AutomationBench [@shepard2026automationbench] combines cross-application coordination, autonomous API discovery, and policy adherence with programmatic end-state checks and a public-vs.-private split; its design directly informs PXM-Bench's dual-split model and tool-access ablations. CRMArena-Pro [@huang2025crmarenapro] evaluates professional business workflows across single- and multi-turn conditions, while AppWorld [@trivedi2024appworld] and $\tau$-bench [@yao2025taubench] ground agent scoring—and $\mathrm{pass}^k$ consistency reporting—in stateful simulated environments.

**Rule following, procedures, and strict structured outputs.** IFEval [@zhou2023ifeval] tests verifiable output constraints, RuleArena [@zhou2025rulearena] examines domain-rule reasoning, SOPBench [@li2026sopbench] grades executable SOP compliance across outcome, step, and trajectory levels, and SOP-Maze [@wang2026sopmaze] probes branch and calculation failures in complex business procedures. JSONSchemaBench [@geng2025jsonschemabench] separates schema conformance from semantic correctness, motivating Track 2's strict RFC 8259 profile [@bray2017rfc8259]. Indirect prompt-injection benchmarks such as BIPIA [@yi2025bipia] and AgentDojo [@debenedetti2024agentdojo] contextualize PXM-Bench's untrusted-payload controls.

**E-commerce and product-data benchmarks.** MAVE [@yang2022mave], WDC-PAVE [@brinkmann2024wdcpave], and WDC Products [@peeters2024wdcproducts] benchmark attribute extraction, normalization, and entity matching. Broader e-commerce suites—Shopping MMLU [@jin2024shoppingmmlu] across multi-task online shopping skills and eCeLLM/ECInstruct [@peng2024ecellm] for generalized e-commerce instruction following—focus primarily on comprehension and customer-facing tasks. PXM-Bench complements this literature by isolating **downstream, multi-cutoff, policy-governed catalog release operations** inside mutable enterprise systems. BetterBench [@reuel2024betterbench] frames our benchmark lifecycle documentation and verification receipts, while LiveBench [@white2025livebench] motivates fresh-seed contamination mitigation.

## 8. Authorship, disclosures, and artifact access

**Author.** Luke Thompson serves as fractional AI Practice Lead at Ntara and is the sole author responsible for the manuscript, its interpretation, and publication decisions.

**AI contributions.** Claude, ChatGPT, and Gemini model families assisted with research synthesis, code/specification review, audit verification, and drafting support during internal PXM-Bench development. All published facts and verification receipts in this paper were independently re-executed locally against commit `c25086c` with deterministic tooling. External practitioner validation and independent replication remain open.

**Funding and competing interests.** This work was funded by Ntara, with no external vendor sponsorship. Luke Thompson serves as fractional AI Practice Lead at Ntara. Ntara provides product experience consulting, and the private core repository contains operational domain material relevant to commercial PXM engagements. All benchmark policies and data are fictional and do not evaluate or endorse specific vendor platforms.

**Public vs. proprietary artifact access.** In the same spirit as Zapier's AutomationBench public/held-out split, [github.com/Theopsguide/pxm-bench-public](https://github.com/Theopsguide/pxm-bench-public) publishes this manuscript, three vector PDF figures, `docs/deterministic-grading-spec.md`, and the **scrubbed 30-task `public_dev` candidate split** (`PXM-001`–`PXM-030` briefs, schemas, SOPs, and inputs only) under **All Rights Reserved** (viewing, inspection, verification, and citation only; no redistribution, modification, derivative works, or commercial reuse without prior written permission from the rights holders, **Luke Thompson and Ntara**). The 30 held-out `private_eval` evaluation twins, all `evaluator/` directories (gold answers, `world.json`, `grading.json`), task/seed generators, 60 clean-room dynamic solvers, `Q1`–`Q13` implementation code, and execution runners remain strictly proprietary in the private `Theopsguide/PXM-Bench` repository. Review-access inquiries may be opened via GitHub Issues on the public repository or through Ntara. No comparative model rankings are reported in this edition.
