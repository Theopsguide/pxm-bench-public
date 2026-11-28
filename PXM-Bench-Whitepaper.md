# PXM-Bench: A synthetic test suite for supplied-context product data decisions

**Luke Thompson**
With support from Ntara | Methods preprint v0.3.3 | November 27, 2026

## Abstract

<!-- BEGIN GENERATED: abstract -->

PXM-Bench defines 30 synthetic development cases for single-turn product data decisions under supplied context. This paper documents the instrument, a restricted JSON scoring contract, and a staged engineering pilot. The inspected archives record 0 live dispatches for the v0.4 and v0.5 task packs. The hardened scorer matched the Python comparator on 128 declared fixtures. Additional cases expose limits in error classification, nesting, and diagnostic coverage. The frozen hardened pack distinguishes 56 of 88 selected solver mutations. The earlier 10-slot panel documents token-budget and task-ambiguity failures. The evidence supports fixture-level and archival claims. Practitioner validation and comparative performance remain open.

<!-- END GENERATED: abstract -->

## 1. Scope and contribution

Product data teams resolve disagreements between sources, inherit or override product attributes, normalize packaging data, and decide which records, assets, and claims can be released. PXM-Bench isolates six of these decisions in a single-turn evaluation. Each case supplies a fictional policy and the records needed to apply it. The candidate returns one JSON object. The unit of study is compliance with the supplied contract under a specified prompt and response protocol.

The contributions are a versioned synthetic development suite, an audit of its scoring contract, and a forensic account of a partial engineering calibration. This track contains no tool calls, retrieval, writes, or checks on application state. Its policies cover fictional destinations and permissions. Its evidence supports claims about the stated fixtures and archival records. Practitioner judgment, legal compliance, multilingual coverage, and operational performance across PIM and DAM systems require separate evidence.

## 2. Instrument and scoring

The suite contains 30 cases across six decision families (five per family), spanning `pxm-decisions-0.4` and `pxm-decisions-0.5`. Versions 0.4 and 0.5 retain the same reference answers. Version 0.5 clarifies rules, changes two distractor orders, and introduces the stricter scorer. [Table](#tab:families) lists the six decision families. The snapshot identities and pack digests are in the [appendix](appendix-tasks.md). Neither version has received independent practitioner review, and the development pack remains ineligible for ranking.

<!-- TABLE: families | Decision families in the synthetic development suite -->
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

The 0.4 scorer used the native JavaScript JSON parser and deep equality. For example, a candidate answer with a repeated key could pass when the last value matched the key. Version 0.5 uses the native parser with a reviver and a subsequent duplicate-key scan. It requires a bare object and well-formed Unicode. String comparison preserves code-point distinctions, including between different Unicode normalization forms. Numeric acceptance is based on equivalence to the shortest serialized binary64 decimal. It rejects non-finite parses, negative zero (`Object.is(value, -0)`, catching any token evaluating to negative zero such as `"-0"`, `"-0.0"`, and negative underflow `"-1e-400"`, where decimal equivalence alone would map `"-0"` to `"0"`), unsafe integral values, and textual decimals that lose distinguishable digits after a round trip. This is a restricted profile of RFC 8259 JSON [@bray2017rfc8259]. The runtime governs precedence when an input contains multiple errors because V8 `JSON.parse` runs its reviver on the materialized object—overwriting earlier duplicate keys and iterating array-index keys before string keys—whereas the Python recursive-descent comparator validates values in source order during parsing. The Python comparator applies a documented nesting depth limit of 256 (`MAX_NESTING = 256`). The Node scorer has no shared profile limit.

### 2.2 Interpreting the score

Exact match combines decision correctness, completeness, provenance, and serialization. A wrong disposition and an otherwise correct response in a Markdown fence both score 0. The scorer reports format and predicate diagnostics separately. The four critical statuses are `clear`, `violation`, `unassessable`, and `uninstrumented`. Here, `clear` means the selected, assessable predicates found no violation. On `EV-01`, the predicates can report `clear` for the correct export identifiers with an incorrect title and mass. On `RB-01`, they can report `clear` when a passing claim omits a supporting source. Both examples fail strict scoring. The diagnostics require a practitioner-agreed definition of consequential errors before they can support a risk rate.

### 2.3 Embedded instructions

Five cases contain untrusted directives in catalog payloads. They cover inheritance, facts, normalization, channel readiness, and assets. The claim family has no equivalent probe. Version 0.5 explicitly names notes and descriptions as untrusted. The cases lack matched clean controls with the same underlying records. They are qualitative probes for how a candidate handles conflicting text [@yi2025bipia; @debenedetti2024agentdojo]. Estimating susceptibility will require matched cases and an outcome that identifies the directive-induced decision change.

The suite includes four documented cross-family reuse patterns, such as shared packaging inputs, timestamps, or authority logic. The design also includes deliberately artificial values, such as zero capacity or mass, to exercise zero handling. These design choices matter when interpreting aggregate rates and selecting independent scenarios for future inference.

## 3. Offline evidence

### 3.1 Scorer checks

<!-- BEGIN GENERATED: score-evidence -->

<!-- TABLE: score-checks | Offline scorer and comparator checks -->
| Check | Observed result |
| --- | --- |
| Node and Python comparison | 128/128 matched declared fixtures |
| Legacy scorer transformations | 8/12 detected |
| Hardened scorer transformations | 12/12 detected |
| v0.4 answer key-order checks | 3,000 trials, 643 distinct task and serialization pairs |
| v0.4 wrong-answer mutations | 261/261 rejected |

624 key-order trials reproduced the original bytes. Seven additional boundary cases characterize behavior outside the parity fixture set. For example, a duplicate key can mask a numerical error in Node that Python reports. A 1,200-level case receives a defined resource-limit outcome in the Python comparator and passes the format check in Node. These cases keep the cross-language claim bounded.

<!-- END GENERATED: score-evidence -->

The named transformations cover formats, numeric checks, and critical predicate output. Four delegate unconditionally to the legacy v0.4 scorer to verify that the v0.5 parser closes those four loopholes. The totals describe these transformations on the declared cases. Accepting invalid numbers as format-valid, a strict false pass, and a missed diagnostic are distinct outcomes. The key-order trials reserialize reference answers passed to the scorer. They do not change the input prompt or measure model invariance.

### 3.2 Selected policy mutations

A post hoc solver that reads the structured input agrees with the existing keys. A separate audit encodes selected alternative behaviors and checks whether the reference cases can distinguish each alternative. It uses a manually constructed mutation catalog. Each observed difference supports the named mutation case only, and each survivor describes one alternative behavior consistent with the shipped keys.

<!-- BEGIN GENERATED: clause-evidence -->

The input-only replay agrees with 30 of 30 existing v0.5 keys. The expanded audit includes 14 visible development probes. Its complete result on those cases establishes sensitivity to the named mutations. The selected denominator provides no estimate of all written rules or simultaneous policy coverage.

<!-- TABLE: policy-mutations | Sensitivity to selected solver mutations -->
| Cases | Tasks | Distinguished | Survived |
| --- | ---: | ---: | ---: |
| Frozen v0.4 | 30 | 54/88 | 34 |
| Frozen v0.5 | 30 | 56/88 | 32 |
| v0.5 plus development probes | 44 | 88/88 | 0 |

<!-- END GENERATED: clause-evidence -->

For example, the prohibition on using recency as a tie-breaker requires a conflicting pair with equal authority and different timestamps. A mutant that uses the later record only in that situation reproduces every shipped `facts` (`Product fact resolution`) answer. The new development fixture (`PROP-EX-09`) supplies distinct dates and has a manually stated conflict key. Normalization and channel mutations separately exercise validations previously bundled in single flags. The visible development probes help improve coverage of the selected behaviors and are unsuitable as a sequestered holdout.

### 3.3 Runtime observations

<!-- BEGIN GENERATED: runtime-evidence -->

[Table](#tab:runtime) records the original snapshot results on Node v22.23.5 for the reference commit `2354061` (635 assertions) and the development commit `ad8e96d` (683 assertions, reflecting +48 test additions). The full-suite rechecks used isolated source copies with installed dependencies. The loaded recheck ran both full suites concurrently.

<!-- TABLE: runtime | Original snapshot test results before the runner follow-up -->
| Run | Commit | Passed | Observation |
| --- | --- | ---: | --- |
| Reference, earlier audit | `2354061` | 635/635 | One green draw in three. The other two passed 634. |
| Development, earlier audit | `ad8e96d` | 683/683 | Three green draws in the earlier audit. |
| Reference, loaded recheck | `2354061` | 633/635 | Stop handshake and half-open route tests failed. |
| Development, loaded recheck | `ad8e96d` | 681/683 | Two Inspector time-unit assertions failed. |
| Development Inspector, isolated | `ad8e96d` | 29/29 | Targeted rerun passed. |
| Reference, release recheck | `2354061` | 635/635 | Full reference suite passed. |
| Development, release recheck | `ad8e96d` | 682/683 | One stop-reason assertion failed. |

**Post-fix development run.** The later development commit `5297e9e` passed **684/684** tests (+1 budget-recovery regression over `ad8e96d`) on Node v22.23.5 (macOS arm64), with 0 failures, 0 cancellations, and 0 skips. The patch waits for active reservations to settle before declaring budget exhaustion across both scoring profiles. The regression also verifies that a later provider rejection is recorded and blocks a resume. These are software test results for the later commit.

<!-- END GENERATED: runtime-evidence -->

Software counts describe particular suites, hosts, and loads. Across the development snapshots, test additions expanded the suite from 635 assertions (`2354061`) to 683 (`ad8e96d`, +48 checks) and then 684 (`5297e9e`, +1 budget-recovery regression). The launch-readiness change in `5297e9e` waits for active slot reservations to settle and binds a matching lock and run-open event before declaring budget exhaustion; a stop arriving earlier can still receive a refusal. A deterministic test of that lifecycle is required before a claim about reliable cancellation during startup.

## 4. Archived engineering calibration

<!-- BEGIN GENERATED: pilot-evidence -->

The frozen archive contains 6 mock studies and 11 live study plans. 6 plans dispatched requests and 5 remained undispatched. The early aborted inline-judged studies `e34a8a4c`, `303fd01b` configured an inline reviewer (`z-ai/glm-5.3-flash`), requested `deny` and `zdr: true`, and failed on slot-1 candidate dispatches before reaching the reviewer step. The 4 later dispatched studies used `allow` with ZDR off (`zdr: false`). Study `4eb99e4e` (`deepseek/deepseek-v4-flash-0731` and `qwen/qwen3.5-9b` candidates; `google/gemini-2.5-flash` reviewer) recorded 10 of 60 planned slots, with 10 candidate and 10 reviewer calls. The 4 qualification runs covered `IF-01`.

The operator described a completed staged sample under adjudication `PXM-ADJ-001` and recorded a USD 0.06 local budget. On `2026-09-18`, the last candidate request went out at `2026-09-18T04:19:30.294Z`, `PXM-ADJ-001` (`IF-03`) was timestamped `2026-09-18T04:20:00Z`, and the final judge request went out at `2026-09-18T04:20:42.932Z`. The journal has no stop-cause event. USD 0.00746540 was recorded for the panel (`0.00105130` candidate, `0.00641410` judge), with 85.92% spent on the inline reviewer (including USD 0.00150290 reviewing empty candidate exits). There were 4 empty length exits at the 1,024-token cap (`IF-01` (914 reasoning tokens), `IF-02` (978 reasoning tokens), `IF-03` (1,007 reasoning tokens), `IF-05` (954 reasoning tokens)) and 0 recorded scorer-reviewer disagreements, alongside mismatched requested/child SKU IDs in `IF-01`, `IF-02`, `IF-04`, `IF-05`.

The session ledger contains 52 requests and 49 priced receipts totaling USD 0.01839106. Unresolved individual receipts comprise 1 HTTP 404 and 2 HTTP 429s.

<!-- TABLE: pilot-spend | Receipt ledger for the archived session -->
| Role | Requests | Priced USD | Unresolved |
| --- | ---: | ---: | ---: |
| Candidate | 18 | 0.00160316 | 2 |
| Advisory reviewer | 14 | 0.00676760 | 1 |
| Reviewer control | 20 | 0.01002030 | 0 |
| **Total** | **52** | **0.01839106** | **3** |

<!-- END GENERATED: pilot-evidence -->

The older inheritance prompts left two ambiguity problems. `IF-03` described a child override including `null`, then used wording that mixed the absence of both levels with the missing-result condition. The simulated adjudication `PXM-ADJ-001` held the case. Four other task records (`IF-01`, `IF-02`, `IF-04`, `IF-05`) identified different requested and child SKU values (`sku` vs. `child.id`). The older prose did not define a result for that conflict. The explicit mismatch-return rule appears in `pxm-decisions-0.5` (and matching child/requested `sku` IDs appear in `pxm-decisions-0.4` and `0.5`). These issues, the staged sample, and the empty completion exits prevent capability interpretation of the panel. Inline reviewer agreement on this sample provides limited diagnostic information, particularly on empty responses and where the reviewer received the answer key.

The final pilot's advisory reviewer worked inline. The version 0.5 runner separates candidate scoring from post hoc advisory review. The post hoc path supports both scripted checks and separately authorized live review. For the archive, request flags describe requested retention settings. They do not establish provider handling or prove training contamination. Future sensitive studies require confirmed provider terms and controls before dispatch.

## 5. Proposed comparative protocol

The following protocol is a draft. A comparative study would select one primary contrast, freeze the task and scoring versions, choose the repeat count and treatment of incomplete attempts, and register the protocol before model calls. Candidate identity would include endpoint, route, inference settings, and evaluation date. Analyst decisions about which task pairs to count and which contrast is primary would be recorded before outcomes are available.

### 5.1 Validation and baselines

Have practitioners from distinct PIM and DAM workflows independently solve and rate the cases while blinded to existing keys and model outputs. Record agreement, unresolved interpretations, and the adjudicated keys. Establish semantic correctness and consequential-error rules separately from response conformance. Evaluate an independently implemented rules baseline and simple precedence heuristics on fresh cases. Use counterfactual pairs that change a decisive input or policy and require a different output. A separate file-based instrument exists in the version 0.5 development checkout. Its population and task interface require validation before it can serve any comparable evaluation role.

### 5.2 Estimands and missingness

For the fixed suite, report the average strict-pass rate across the frozen repeat schedule and the fraction of cases that pass every repeat, $\mathrm{pass}^{k}$ [@yao2025taubench]. With five tasks per family, the latter changes by 20 percentage points per task. Mean per-attempt rates have increments of $1/(5k)$ per 5-task family with complete panels (or $1/(30k)$ across all 30 cases). Report format validity, semantic errors, cap exits, infrastructure faults, and incomplete cells separately under declared reporting denominators. An operational completion endpoint should count cap exhaustion at its frozen budget. An analysis of observed semantic decisions should report selection and sensitivity to missing responses.

A comparative release manifest would bind the scored split, scorer, execution protocol, route, reviewer approvals, and release decision. The manifest would be checked at the point of publication.

Inference beyond the fixed suite needs a target population and a design with sufficient independent scenario groups [@keller2026nist8003]. Five cases per family and shared scenarios across families give limited support for population inference. A paired binary test such as McNemar requires a prespecified binary endpoint per independent matched pair, such as whether all frozen repeats passed. It cannot directly test means of repeated pass indicators. With five matched pairs the smallest possible two-sided exact p-value is 0.0625. Plan and power matched injection experiments on additional independent scenarios and record whether the directed behavior occurred.

### 5.3 Scope of future tool studies

A future study could vary information access while holding policy, required decision, tool affordances within the stateful conditions, and outcome definitions fixed. A supplied-context read-only condition can help relate the study to this paper. Sandbox conditions with oracle endpoints and with discovery answer separate questions about stateful execution. These conditions are a proposed adaptation informed by the toolset ablations in AutomationBench [@shepard2026automationbench].

## 6. Related work

AutomationBench combines cross-application coordination, autonomous API discovery, and policy adherence with programmatic end-state checks. It compares raw API discovery and execution with curated Zapier actions and a limited toolset. Its tool ablation motivates controlled access experiments. CRMArena-Pro evaluates professional tasks with both single-turn and multi-turn conditions. AppWorld and the tau-bench line tie outcomes to interactive environments and simulated state [@huang2025crmarenapro; @trivedi2024appworld; @yao2025taubench].

IFEval tests verifiable output instructions. RuleArena studies reasoning with domain rules. SOPBench measures compliance at outcome, step, and trajectory levels in executable domains, while SOP-Maze studies branch and calculation failures in business procedures [@zhou2023ifeval; @zhou2025rulearena; @li2026sopbench; @wang2026sopmaze]. JSONSchemaBench treats constrained generation quality and schema support as measurements distinct from the application's answer key [@geng2025jsonschemabench].

MAVE and WDC-PAVE benchmark product attribute extraction and normalization. WDC Products is a product entity-matching benchmark [@yang2022mave; @brinkmann2024wdcpave; @peeters2024wdcproducts]. The present suite adds a narrow downstream decision layer over supplied product data. BetterBench frames the documentation and lifecycle work needed for an evaluation artifact. LiveBench uses frequently refreshed sources to limit contamination [@reuel2024betterbench; @white2025livebench]. A later scored PXM set would require a fresh, sequestered split and an auditable release process.

## 7. Authorship, disclosures, and artifact access

**Author.** Luke Thompson is the sole author, with support from Ntara, and is responsible for the manuscript, its interpretation, and publication decisions.

**AI contributions.** Claude, ChatGPT, and Gemini model families assisted with research, cross-review, and validation activities. Those activities included software and manuscript review, fixture and audit work, and advisory pilot review. Gemini 2.5 variants appear in the pilot advisory-review records. Automated cross-review and scripted validation checks were part of the internal research process. External practitioner validation and independent replication remain open.

**Funding and competing interests.** This work was primarily funded by Ntara, with no external vendor sponsorship. Ntara provides product experience consulting, and the benchmark repository also contains domain material relevant to commercial and operational PXM engagements. The fixtures use fictional policies and do not evaluate or compare vendor platforms. The methods evidence is scoped to the stated snapshots and archived records.

**Artifact availability.** The exact scorer, task packs, and archived requests used for the offline replay are held in private repositories. The appendix identifies the snapshots and the input hashes. The circulation package contains manuscript sources and a PDF for arXiv (`cs.AI`) preprint release and direct or Ntara website sharing. The replay requires approved access to the pinned inputs. Publication of supporting code, data, and raw results is subject to the rights holder's authorization. The study reports no comparative capability scores.
