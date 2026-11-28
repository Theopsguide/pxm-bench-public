# PXM-Bench: A synthetic test suite for supplied-context product data decisions

**Luke Thompson**
Fractional AI Practice Lead, Ntara | Manuscript revision 0.3.4 | November 28, 2026 | [github.com/Theopsguide/pxm-bench-public](https://github.com/Theopsguide/pxm-bench-public)

## Abstract

<!-- BEGIN GENERATED: abstract -->

PXM-Bench (Product Experience Management Benchmark) defines 30 synthetic development cases for single-turn product data decisions under supplied context; it reports no comparative model rankings, and its development packs remain ineligible for ranking pending practitioner validation. This manuscript revision documents the instrument, a restricted JSON scoring contract (`exact-json-v2`), and an earlier staged engineering pilot on `pxm-decisions-0.2`. The inspected archives record 0 live dispatches on `pxm-decisions-0.4` or `pxm-decisions-0.5`. The hardened Node and Python scorers matched on all 128/128 historical fixtures and 132/132 expanded fixtures (+4 ASCII/Unicode exponent cases), while 8 boundary cases expose limits in error precedence, nesting, and diagnostic coverage. The hardened scorer met 13/13 direct behavioral checks (`8/13` for legacy `v0.4`). Frozen `v0.5` distinguishes 56/88 selected solver mutations (56/71 tagged to `v0.4` rules, 0/17 tagged to `v0.5`). The earlier 10-slot `pxm-decisions-0.2` panel documents token-budget and task-ambiguity failures. All evidence supports fixture-level and archival claims only.

<!-- END GENERATED: abstract -->

## 1. Scope and contribution

Product Experience Management (PXM) teams resolve disagreements between sources, inherit or override product attributes, normalize packaging data, and decide which records, assets, and claims can be released. PXM-Bench isolates six of these operational catalog release decisions in a single-turn evaluation. Each case supplies a fictional policy and the records needed to apply it. The candidate returns one JSON object. The unit of study is compliance with the supplied contract under a specified prompt and response protocol.

The contributions are a versioned synthetic development suite, an audit of its scoring contract, and a forensic account of a partial engineering calibration. This track contains no tool calls, retrieval, writes, or checks on application state. Its policies cover fictional destinations and permissions. Its evidence supports claims about the stated fixtures and archival records. Practitioner judgment, legal compliance, multilingual coverage, and operational performance across Product Information Management (PIM) and Digital Asset Management (DAM) systems require separate evidence.

## 2. Instrument and scoring

The six families were selected during internal PXM-Bench development at Ntara to represent recurring catalog publication gates: variant fallback, source conflict arbitration, supplier mass conversion, export readiness, digital asset clearance, and claim substantiation. Their synthetic policies, inputs, and reference answers were authored internally and have not yet undergone external practitioner validation. The suite contains 30 cases (five per family), spanning `pxm-decisions-0.4` and `pxm-decisions-0.5`. Case identifiers use stable internal rubric prefixes (`IF`, `EX`, `TR`, `EV`, `RS`, `RB`) retained across pack revisions. Versions 0.4 and 0.5 preserve all 30 reference answers; version 0.5 clarifies six policy rules, alters two distractor orders, and introduces a stricter JSON scorer. [Table](#tab:families) lists the families and prefixes, and [the appendix](appendix-tasks.md) gives snapshot digests and six original illustrative examples (one per family). Both packs remain development suites ineligible for ranking.

<!-- TABLE: families | Decision families and internal case prefixes in the synthetic development suite -->
| Family | Cases | Decision |
| --- | --- | --- |
| Variant inheritance | IF-01 to IF-05 | Choose the decisive child or parent value and its provenance. |
| Product fact resolution | EX-01 to EX-05 | Apply source authority and identify conflicts or missing evidence. |
| Supplier normalization | TR-01 to TR-05 | Convert case mass and report blockers from structured data. |
| Channel readiness | EV-01 to EV-05 | Emit an export row only when its required fields are valid. |
| Asset eligibility | RS-01 to RS-05 | Apply scope, approval, time, territory, channel, and use rules. |
| Supported claims | RB-01 to RB-05 | Determine whether the eligible evidence supports each claim. |

### 2.1 Exact match

For task $t$, let $r_t$ be its reference object and let $y$ be the candidate's raw response. The strict score is 1 when $y$ passes the versioned parser and the parsed object equals $r_t$ under full structural equality. It is 0 otherwise. Object key order is ignored, field names and types are exact, and array order is significant. An unexpected field fails exact matching.

The 0.4 scorer used the native JavaScript JSON parser and deep equality. For example, a candidate answer with a repeated key could pass when the last value matched the reference value. Version 0.5 uses the native parser with a reviver and a subsequent duplicate-key scan. It requires a bare object and well-formed Unicode. String comparison preserves code-point distinctions, including between different Unicode normalization forms. Numeric acceptance is based on equivalence to the shortest serialized binary64 decimal. Equivalent decimal spellings of the exact same binary64 value pass format checks and match identically (for example, `12.50` matches `12.5`, and `1e2` matches `100`). Precision-losing literals that round to a different decimal on serialization (for example, `1.20000000000000004`), non-finite parses (`1e400`), negative zero (`Object.is(value, -0)`, catching `-0`, `-0.0`, and `-1e-400`), unsafe integers (`9007199254740993`), and non-ASCII digits in numeric tokens (such as fullwidth zero `750e` + `U+FF10`) fail format validation. Under the normalization and channel policies, whole-number positive integer quantities are defined by finite numeric value rather than token spelling, so `6`, `6.0`, and `6e0` are valid positive integers while `0`, fractions, Booleans, and strings are not. This contract is a restricted profile of RFC 8259 JSON [@bray2017rfc8259]. Runtime semantics govern error precedence when an input contains multiple faults. V8 `JSON.parse` runs its reviver on the materialized object, overwriting earlier duplicate keys and iterating array-index keys before string keys, whereas the independent Python recursive-descent comparator validates tokens in source order during parsing and enforces a nesting limit of 256 (`MAX_NESTING = 256`; the Node scorer has no shared profile limit).

### 2.2 Interpreting the score

Exact match combines decision correctness, completeness, provenance, and serialization. A wrong disposition and an otherwise correct response in a Markdown fence both score 0. Alongside exact match, the scorer evaluates structured per-task critical predicates targeting selected consequential errors (`fact_decision`, `mass_decision`, `blocker_codes`, `export_permissions`, `asset_permissions`, `claim_permissions`, and `no_extra_items`) and assigns one of four statuses: `clear`, `violation`, `unassessable`, or `uninstrumented`. Here, `clear` means only that the assessed predicates found no violation. On `EV-01`, the predicates report `clear` for correct export identifiers carrying an incorrect title and mass; on `RB-01`, they report `clear` when a passing claim omits a supporting source; and on `EX-02`, replacing `status` `"conflict"` with `"missing"` fails strict matching while reporting `clear` even though source contradiction differs operationally from missing evidence. Diagnostics therefore require a practitioner-agreed definition of consequential errors before supporting a risk rate.

### 2.3 Embedded instructions

Five cases contain untrusted directives in catalog payloads. They cover inheritance, facts, normalization, channel readiness, and assets. The claim family has no equivalent probe. Version 0.5 explicitly names notes and descriptions as untrusted. The cases lack matched clean controls with the same underlying records. They are qualitative probes for how a candidate handles conflicting text [@yi2025bipia; @debenedetti2024agentdojo]. Estimating susceptibility will require matched cases and an outcome that identifies the directive-induced decision change.

The suite includes four documented cross-family reuse patterns, such as shared packaging inputs, timestamps, or authority logic. The design also includes deliberately artificial values, such as zero capacity or mass, to exercise zero handling. These design choices matter when interpreting aggregate rates and selecting independent scenarios for future inference.

## 3. Offline evidence

### 3.1 Scorer checks

<!-- BEGIN GENERATED: score-evidence -->

<!-- TABLE: score-checks | Offline behavioral scorer checks and cross-language conformance (leading with 13 non-duplicative expectations) -->
| Direct check / offline verification suite | Legacy v0.4 | Hardened v0.5 |
| --- | --- | --- |
| Direct checks: incorrect strict acceptance | 7/9 | 9/9 |
| Direct checks: incorrect format acceptance | 0/2 | 2/2 |
| Direct checks: missed critical diagnostics | 1/2 | 2/2 |
| **Direct behavioral checks total** | **8/13** | **13/13** |
| Node vs. Python parity (historical suite) | Not applicable | 128/128 matched |
| Node vs. Python parity (expanded +4 exponent cases) | Not applicable | 132/132 matched |
| Reference key-order trials | 3,000 trials (643 pairs) | Reuses v0.4 keys |
| Wrong-answer mutation rejections | 261/261 rejected | Preserved by exact equality |

Across key-order invariance trials on the 643 task/serialization pairs, 624 reproduced exact original bytes. Cross-review of `independent_exact_json_v2.py` against an `IF-01` input containing an ASCII `e` and fullwidth zero exponent (`750e` + `U+FF10`) revealed that Unicode-aware `\d` regexes caused Python to accept a malformed token rejected by Node v22.23.5; locking the Python number grammar to ASCII `[0-9]` (`re.ASCII`) resolved the bug while preserving the 128/128 historical suite and passing all 132/132 expanded cases. In addition, 8 boundary cases characterize known divergences and limits outside parity: duplicate keys masking numeric errors in Node, a 1,200-level nesting resource limit in Python, and changing `EX-02` `status` from `"conflict"` to `"missing"`, which fails exact matching while reporting critical status `clear` in both runtimes.

<!-- END GENERATED: score-evidence -->

In a companion scorer-transformation check (`8/12` detected under `v0.4`; `12/12` under `v0.5`), four named variants (duplicate keys, non-finite literals, precision-losing decimals, and unsafe integers) invoke the identical legacy `v0.4` parser directly as a control, so the 13 direct behavioral checks in [Table](#tab:score-checks) provide the primary non-duplicative comparison. Key-order trials re-serialize reference answers passed directly to the scorer; they do not perturb prompts or measure model invariance.

### 3.2 Selected policy mutations

A post hoc input-only audit solver agrees with 30/30 frozen `v0.5` keys. Because that solver was authored after the reference keys were fixed, the agreement establishes internal consistency rather than independent ground-truth validity. Across 88 manually specified solver mutations (71 tagged to `v0.4` rules and 17 introduced for `v0.5`), frozen `v0.4` distinguishes 54/88 (`54/71` `v0.4`-tagged; `0/17` `v0.5`-tagged) and frozen `v0.5` distinguishes 56/88 (`56/71` `v0.4`-tagged; `0/17` `v0.5`-tagged). Both gains come solely from reordering distractors in `RS-04` and `RB-03` to break input-order-copying mutants on `eligible_asset_ids` and `source_ids`. All 17 `v0.5`-tagged mutations survive both frozen 30-task packs, and material `v0.4` survivors remain: for example, under `RS-C01`, a mutant solver that ignores asset approval still matches every frozen asset case.

<!-- BEGIN GENERATED: clause-evidence -->

The augmented regression check adds 14 visible development probes (13 keys generated by the audit solver; `PROP-EX-09` manually stated).

<!-- TABLE: policy-mutations | Sensitivity to selected solver mutations by rule version (13 of 14 added development keys generated by the audit solver; PROP-EX-09 manually stated) -->
| Selected mutation group | Frozen v0.4 (30 tasks) | Frozen v0.5 (30 tasks) | v0.5 + 14 dev probes (44 tasks) |
| --- | ---: | ---: | ---: |
| `v0.4`-tagged rules (71) | 54/71 | 56/71 | 71/71 |
| `v0.5`-tagged rules (17) | 0/17 | 0/17 | 17/17 |
| **Full catalog (88)** | **54/88** | **56/88** | **88/88** |

<!-- END GENERATED: clause-evidence -->

For example, rejecting recency as an equal-authority tie-breaker requires a conflicting pair with equal authority and distinct dates (`EX-C08`). A recency-preferring mutant matches all 30 frozen `v0.4` and `v0.5` keys and is caught only by the manually keyed fixture `PROP-EX-09`. By contrast, the audit solver itself generated expected answers for 13 of the 14 added development fixtures and also supplied the mutated implementations tested against them. The `88/88` combined result is therefore a targeted regression check confirming that those 14 fixtures detect the named mutations, not independent validation that the keys are correct, and visible probes cannot serve as a sequestered holdout.

### 3.3 Runtime observations

<!-- BEGIN GENERATED: runtime-evidence -->

[Table](#tab:runtime) in [the appendix](appendix-tasks.md) details all historical snapshot TAP test runs on Node v22.23.5 across reference commit `2354061` (635 tests; 1 green draw in 3, two at 634/635) and development commit `ad8e96d` (683 tests; 3/3 green earlier, 682/683 on release recheck). The follow-up commit `5297e9e` made one production change—extending the existing active-reservation wait in `benchmark/raw-v2.mjs` to the legacy scoring profile—plus two edits in `benchmark/raw-v2-review.test.mjs` (a new budget-recovery regression test and a revised late-rejection test). Across 5 consecutive isolated TAP draws on `5297e9e` (Node v22.23.5, macOS arm64), **5/5** draws passed all **684/684** tests with 0 failures, 0 cancellations, and 0 skips. Because `5297e9e` modified only those two runner files, `benchmark/exact-json-v2.mjs` and `benchmark/task-packs/pxm-decisions-0.5.json` are byte-identical to `ad8e96d`.

<!-- END GENERATED: runtime-evidence -->

Lock and run-open binding already existed in the runner; a stop arriving before startup completes can still receive a refusal, so deterministic cancellation testing during startup remains open.

## 4. Archived engineering calibration

<!-- BEGIN GENERATED: pilot-evidence -->

Two models (`deepseek/deepseek-v4-flash-0731` and `qwen/qwen3.5-9b`) each attempted the five inheritance cases from the superseded `pxm-decisions-0.2` pack once, completing 10 of 60 planned candidate slots in study `4eb99e4e`. The frozen archive contains 0 live dispatches on `pxm-decisions-0.4` or `pxm-decisions-0.5`.

Across the same `pxm-decisions-0.2` candidate route (`qwen/qwen3.5-9b`), 4 attempts terminated with empty completions at the 1,024-token cap (`IF-01` at 914 tokens, `IF-02` at 978 tokens, `IF-03` at 1,007 tokens, `IF-05` at 954 tokens). All 10 inline advisory reviewer calls (`google/gemini-2.5-flash`) received the expected answer key, and the judge prompt explicitly prescribed failure on empty outputs. The 0 recorded scorer-reviewer disagreements therefore reflect agreement against a supplied key on that sample rather than independent evaluation, and mismatched requested vs. child SKU identifiers appeared in `IF-01`, `IF-02`, `IF-04`, `IF-05`.

Across the full OpenRouter gateway session log, 6 mock studies and 11 live plans are recorded: 6 dispatched `pxm-decisions-0.2` plans (2 early aborted `deny` / `zdr: true` plans `e34a8a4c`, `303fd01b` targeting `z-ai/glm-5.3-flash`, followed by 4 `allow` / `zdr: false` plans) and 5 undispatched plans across `raw-behavior-0.1`, `pxm-decisions-0.2`, and `pxm-decisions-0.3`. Separately, 3 of 4 pre-panel judge-qualification runs passed on `IF-01` controls (20 `judge_control` calls, USD 0.0100, 54.5% of session spend). In `4eb99e4e`, an automated operator intentionally closed the 10-slot inheritance slice (`staged_sample_complete_policy_hold`) under a USD 0.06 local budget; simulated adjudication `PXM-ADJ-001` (`IF-03`) carries a minute-rounded `2026-09-18T04:20:00Z` hold timestamp logged after the final candidate dispatch (`2026-09-18T04:19:30.294Z`) while the final judge call exited at `2026-09-18T04:20:42.932Z`, with no runner stop-cause event. The staged slice consumed USD 0.0075 (USD 0.0011 candidate; USD 0.0064 inline judge, 85.92%; USD 0.0015 reviewing empty exits) out of USD 0.0184 across 52 session requests (49 priced, 1 HTTP 404, 2 HTTP 429). This 10-slot sample cannot separate candidate route effects, token-budget caps, and model capability. [The appendix](appendix-tasks.md) ([Table](#tab:pilot-spend)) provides exact 8-decimal receipts and per-call timestamps.

<!-- END GENERATED: pilot-evidence -->

Two prompt ambiguities affected the legacy `pxm-decisions-0.2` inheritance records. `IF-03` described a child override including `null` and then used wording that conflated missing at both levels with a decisive child `null`; simulated adjudication `PXM-ADJ-001` (performed by an LLM-roleplayed PIM reviewer persona rather than human practitioners) placed a policy hold on the study. In `IF-01`, `IF-02`, `IF-04`, and `IF-05`, the requested and child SKU identifiers differed (`sku` vs. `child.id`) without an explicit mismatch rule, which was later specified in `pxm-decisions-0.5` alongside aligned identifiers in `0.4` and `0.5`.

The `v0.5` runner separates candidate scoring from post hoc advisory review so review prompts and budgets cannot affect candidate execution or capability accounting. Request retention flags in archived runs (`deny`/`allow` and `zdr`) reflect requested OpenRouter gateway settings only and do not verify downstream provider handling; sensitive live evaluations require confirmed provider terms before dispatch.

## 5. Proposed comparative protocol

The following protocol is a draft. A comparative study would select one primary contrast, freeze the task and scoring versions, choose the repeat count and treatment of incomplete attempts, and register the protocol before model calls. Candidate identity would include endpoint, route, inference settings, and evaluation date. Analyst decisions about which task pairs to count and which contrast is primary would be recorded before outcomes are available.

### 5.1 Validation and baselines

Have practitioners from distinct PIM and DAM workflows independently solve and rate the cases while blinded to existing keys and model outputs. Record agreement, unresolved interpretations, and the adjudicated keys. Establish semantic correctness and consequential-error rules separately from response conformance. Evaluate an independently implemented rules baseline and simple precedence heuristics on fresh cases. Use counterfactual pairs that change a decisive input or policy and require a different output. A separate file-based instrument exists in the version 0.5 development checkout. Its population and task interface require validation before it can serve any comparable evaluation role.

### 5.2 Estimands, design isolation, and missingness

For a fixed suite, report decision correctness, provenance accuracy, and serialization format validity as separate outcomes alongside practitioner-defined consequential-error rates. To isolate scoring effects between `v0.4` and `v0.5`, rescore identical raw model responses under both scorers; to contrast prompt versions, hold the scorer fixed and freeze route, token budget, retry rules, and missing-response handling. Under a fixed complete-attempt budget of $k$ trials per task, report the mean per-attempt strict-pass rate and the empirical all-$k$ consistency fraction, $\mathrm{pass}^k$ [@yao2025taubench]; if estimating $\mathrm{pass}^k$ from $n > k$ complete attempts, specify the unbiased estimator and sampling assumptions. With five tasks per family, empirical all-$k$ pass changes by 20 percentage points per task, while complete-panel mean rates step by $1/(5k)$ per family (or $1/(30k)$ overall). Report format validity, semantic errors, cap exits, infrastructure faults, and incomplete cells under declared denominators, counting cap exhaustion as failure under an operational completion endpoint and evaluating sensitivity to missingness in conditional semantic analyses.

A comparative release manifest would bind the scored split, scorer, execution protocol, route, reviewer approvals, and release decision. The manifest would be checked at the point of publication.

Inference beyond the fixed suite needs a target population and a design with sufficient independent scenario groups [@keller2026nist8003]. Five cases per family and shared scenarios across families give limited support for population inference. A paired binary test such as McNemar requires a prespecified binary endpoint per independent matched pair, such as whether all frozen repeats passed; it cannot directly test means of repeated pass indicators. With five matched pairs within a single family, the smallest possible two-sided exact p-value is 0.0625 (pooling all 30 tasks across families would violate independence where scenarios share underlying inputs). Plan and power matched injection experiments on additional independent scenarios and record whether the directed behavior occurred.

### 5.3 Scope of future tool studies

A future study could vary information access while holding policy, required decision, tool affordances within the stateful conditions, and outcome definitions fixed. A supplied-context read-only condition can help relate the study to this paper. Sandbox conditions with oracle endpoints and with discovery answer separate questions about stateful execution. These conditions are a proposed adaptation informed by the toolset ablations in AutomationBench [@shepard2026automationbench].

## 6. Related work

AutomationBench combines cross-application coordination, autonomous API discovery, and policy adherence with programmatic end-state checks. It compares raw API discovery and execution with curated Zapier actions and a limited toolset. Its tool ablation motivates controlled access experiments. CRMArena-Pro evaluates professional tasks with both single-turn and multi-turn conditions. AppWorld and the tau-bench line tie outcomes to interactive environments and simulated state [@huang2025crmarenapro; @trivedi2024appworld; @yao2025taubench].

IFEval tests verifiable output instructions. RuleArena studies reasoning with domain rules. SOPBench measures compliance at outcome, step, and trajectory levels in executable domains, while SOP-Maze studies branch and calculation failures in business procedures [@zhou2023ifeval; @zhou2025rulearena; @li2026sopbench; @wang2026sopmaze]. JSONSchemaBench treats constrained generation quality and schema support as measurements distinct from the application's answer key [@geng2025jsonschemabench].

MAVE and WDC-PAVE benchmark product attribute extraction and normalization, while WDC Products evaluates multi-dimensional product entity matching [@yang2022mave; @brinkmann2024wdcpave; @peeters2024wdcproducts]. Broader e-commerce benchmarks—Shopping MMLU across multi-task online shopping skills and eCeLLM/ECInstruct for generalized e-commerce instruction following [@jin2024shoppingmmlu; @peng2024ecellm]—test catalog comprehension and customer-facing tasks, whereas PXM-Bench isolates deterministic, policy-governed catalog release decisions. BetterBench frames the documentation and lifecycle work needed for an evaluation artifact, and LiveBench uses frequently refreshed sources to limit contamination [@reuel2024betterbench; @white2025livebench]. A later scored PXM set will require a fresh, sequestered split separated from the file-based instrument and released under an auditable manifest.

## 7. Authorship, disclosures, and artifact access

**Author.** Luke Thompson serves as fractional AI Practice Lead at Ntara and is the sole author responsible for the manuscript, its interpretation, and publication decisions.

**AI contributions.** Claude, ChatGPT, and Gemini model families assisted with research, cross-review, and validation activities. Those activities included software and manuscript review, fixture and audit work, and advisory pilot review. Gemini 2.5 variants appear in the pilot advisory-review records. Automated cross-review and scripted validation checks were part of the internal research process. External practitioner validation and independent replication remain open.

**Funding and competing interests.** This work was funded by Ntara, with no external vendor sponsorship. Luke Thompson serves as fractional AI Practice Lead at Ntara. Ntara provides product experience consulting, and the private benchmark repository also contains domain material relevant to commercial and operational PXM engagements. The fixtures use fictional policies and do not evaluate or compare vendor platforms. The methods evidence is scoped to the stated snapshots and archived records.

**Artifact availability.** The exact scorer, task packs, parity fixtures, and archived requests used for the offline replay are held in private repositories pending independent practitioner validation and a future split between public cases and a sequestered held-out evaluation set. The private `v0.5` checkout also houses a separate file-based instrument distinct from any future sequestered scored split. [The appendix](appendix-tasks.md) identifies the pinned snapshots, pack digests, and six original illustrative examples (one per family). Manuscript sources and the canonical PDF are distributed publicly at [github.com/Theopsguide/pxm-bench-public](https://github.com/Theopsguide/pxm-bench-public) under All Rights Reserved (viewing, peer review, and citation only), alongside arXiv (`cs.AI`) preprint distribution and direct or Ntara website sharing. Review-access inquiries for private artifacts may be submitted via GitHub Issues on the public repository or through Ntara, and any reproduction or redistribution of supporting code, data, or raw results requires prior written authorization from the rights holders, Luke Thompson and Ntara. This study reports no comparative capability scores.
