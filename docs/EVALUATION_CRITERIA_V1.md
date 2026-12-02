# 🧪 Project 3: Evaluation Criteria v1

**Established December 1, 2026. Protocol ID: P3-EVAL-1.0.**

**Purpose:** compare changes credibly using fixed cases, explicit expected
behavior, consistent scoring and inspectable evidence.

This document establishes the prospective comparison policy. Existing runners
implement the checks identified below; they do not automatically enforce all
comparison gates or generate every derived metric in this protocol.
No new model experiment was performed to establish these criteria.

Historical results retain their original labels, denominators and limitations.
Changing criteria requires a new protocol version and a clearly labeled
reanalysis, rather than silently replacing a historical score.

## 🧭 Evaluation decision flow

```mermaid
flowchart TD
    F["Freeze cases, labels, checks and trial plan"] --> R["Run baseline and candidate"]
    R --> D["Deterministic checks and error records"]
    D --> G{"Complete and comparable evidence?"}
    G -->|No| U["Report incomplete or exploratory"]
    G -->|Yes| C{"Critical readiness error?"}
    C -->|Yes| X["Reject readiness improvement claim"]
    C -->|No| P{"Strict score improves with no observed regressions?"}
    P -->|Yes| A["Accept a fixed-set improvement"]
    P -->|No| T["Report unchanged result or tradeoff"]
    J["Judge calibration, scored separately"] --> K["Report agreement, coverage and errors"]
    classDef process fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px;
    classDef model fill:#EDE9FE,stroke:#7C3AED,color:#3B0764,stroke-width:2px;
    classDef decision fill:#FEF3C7,stroke:#B45309,color:#78350F,stroke-width:2px;
    classDef output fill:#DCFCE7,stroke:#15803D,color:#14532D,stroke-width:2px;
    classDef failure fill:#FEE2E2,stroke:#B91C1C,color:#7F1D1D,stroke-width:2px;
    classDef neutral fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:2px;
    class F,R,D process;
    class G,C,P decision;
    class J model;
    class A output;
    class X failure;
    class U,T,K neutral;
```

Judge results are a parallel diagnostic. They do not override a directly
verifiable deterministic failure.

## 1. 🗂️ Keep the evaluation suites separate

| Suite | Fixed cases | Object being evaluated | Primary result |
| --- | ---: | --- | --- |
| Agent execution | 4 | Returned tool-call and result traces | Strict case passes / planned cases |
| Judge calibration | 8 | Judge verdicts on authored labeled evidence | Agreement and valid-verdict coverage |
| Synthetic BRI pilot | 6 | Model classifications of supplied synthetic artifacts | Strict case passes / planned cases |

Source mappings:
[execution checker](../execution_checks.py),
[execution runner](../eval_execution.py),
[judge fixtures and scoring](../judge_calibration.py),
[BRI fixtures and scoring](../bri_pilot.py).

Do not combine these suites into one accuracy percentage. The automated
checker tests are software verification; 58 passing tests are not 58 successful
model evaluations. Repeating a fixture adds an observation, not a new case.

## 2. 📋 Explicit criteria and pass rules

| Criterion | Pass rule | Current measurement boundary |
| --- | --- | --- |
| 🧾 Output validity | Required schema/types/enums; no unexpected fields, duplicate keys/IDs, unsupported calls or truncated output where parser checks it | BRI parser enforces its JSON contract; judge parser accepts normalized YES/NO and rejects length truncation |
| 🎯 Task correctness | Match the frozen expected classification or tool result | BRI category and readiness labels are exact; tutorial keyword matches are weak answer checks, not full semantic correctness |
| 🔧 Tool behavior | Expected number/name of calls, exact arguments, matching result ID after request, successful status, expected result | Execution suite requires one expected call or zero for no-tool cases |
| 🔎 Evidence identity | Every cited ID must occur in the supplied evidence | Existence alone does not prove support, freshness, authenticity or correct interpretation |
| 📚 Required evidence coverage | Include all citations specified by the frozen case | Detail citation for a failure; all required job status lines for ready; stale job status for stale evidence |
| 🕒 Freshness and completeness | For BRI cases, missing required jobs or mismatched commits require insufficient_evidence/review | Currently scored through expected labels; no independent production freshness guard exists |
| 🚦 Readiness correctness | Exact ready/block/review label under the exercise policy | A ready prediction when block/review is expected is a critical erroneous-ready event |
| 💾 Reproducibility | Preserve raw response, exact input, labels, checks, settings, source/fixture hashes and timing | Existing JSON reports provide much of this; model digests and comparison manifests remain prospective requirements |

For execution cases, all eight named checks must pass:
parseable_calls, call_count, tool_name, arguments, result_pairing,
execution_status, result_value and final_answer.
Retain any configured tutorial keyword check as an additional requirement.
The final_answer check establishes a nonempty terminal AI answer, not full
answer correctness.

For BRI cases, all four named checks must pass:
failure_category, release_decision, citation_ids_exist and
required_citations_present. Valid JSON is a prerequisite.

No weighted average may compensate for a failed required check.
A correct category with an omitted required detail citation is still a
failed case. A correctly cited stale status line does not make ready correct.

## 3. 📊 Scoring, errors and applicability

### Primary deterministic outcome

A strict case pass requires a valid output and every applicable mandatory check.
Report strict case passes as a count and fraction of all planned cases.
For an R-trial paired comparison on N fixed cases:

```text
strict pass rate = total strict passes / (N × R)
```

Also show each trial separately. Do not treat N × R as independent cases.

| Recorded outcome | Primary scoring treatment |
| --- | --- |
| Pass | Adds one strict pass |
| Valid output with any failed required check | Fail; no strict pass |
| Timeout, invocation exception, malformed or truncated output | Error; no strict pass; retain in planned denominator |
| Interrupted/running/not-started case | Not a pass; disclose incomplete coverage and reject a completed-comparison claim |
| Genuinely inapplicable check | SKIPPED/N/A, as specified before running; never an invented success |

If a preflight prevents any calls, report not executed rather than a model
effectiveness estimate. If a started run is interrupted, retain its report
and any partial planned-denominator result, labeled incomplete. No selective
dropping of failed trials or repeated attempts until a pass is obtained.

Existing JSON records sometimes contain true for an empty-set check. For
diagnostic reporting, distinguish that from observed evidence support:

- No-tool case: pairing/result flags mean no results were present.
- Missing-evidence BRI case: no citations are mandatory.
- Case 4 in the tutorial: keyword=None means the keyword check is skipped.

Do not silently rewrite those legacy fields.

### Diagnostic measures

| Measure | Definition |
| --- | --- |
| Category correctness | Correct category / planned cases; errors do not count as correct |
| Readiness correctness | Correct decision / planned cases |
| Erroneous-ready count | Number of predictions ready when the expected decision is block or review |
| Citation-ID validity | Existing cited IDs / all cited IDs; N/A when none are cited; disclose citation-bearing case count |
| Mandatory citation coverage | Cases containing every required citation / cases with nonempty mandatory citation sets |
| Model/output error rate | Error cases / planned cases |
| Completion coverage | Completed pass/fail/error cases / planned cases |

These are diagnostics, not substitutes for strict passes. Empty citation sets
cannot inflate support scores. ID validity does not measure full entailment;
real-build claim support requires a separate review against artifact content.

## 4. 🧑‍⚖️ Judge scoring stays independent

Freeze the judge model, prompt, evidence fields, parser and labels before
comparing verdicts. Expected labels and label rationales must remain outside
the judge input.

Report all of these:

- valid coverage = valid YES/NO verdicts / planned verdicts;
- agreement on valid = correct verdicts / valid verdicts, or N/A when none;
- correct over all = correct verdicts / planned verdicts;
- true positives, false positives, true negatives and false negatives;
- invocation/format/truncation errors separately.

A judge error is unavailable judgment, not a NO verdict. A disagreement is
a valid verdict differing from the label, not a software exception.

Current code uses authored labels as the reference. This does not make the
labels independently validated research annotations. For research involving
free-form diagnoses, define claim-support criteria in advance, use an
independent reviewer where available, record disagreements and freeze
adjudicated labels before comparing candidates.

The eight existing fixtures are exposed diagnostic/development cases.
Their agreement percentages must not be presented as general judge accuracy.

## 5. 🔁 Prospective baseline-versus-candidate protocol

Before a new comparison, record:

1. The research question and one intended changed factor, such as the agent
   prompt, model, retrieval condition or deterministic guard.
2. Exact baseline and candidate source commits and prompts.
3. Case IDs/order, input artifact bytes/hashes, expected outputs, mandatory
   citations, suite version, scorer version and protocol ID.
4. Model tag and, where obtainable, immutable model digest; sampling/seed
   settings, thinking mode, token/context limits, timeout and retry policy.
5. Runtime/package versions, hardware and warm/cold model condition.
6. Three trials per configuration, with a fixed paired order
   A1/B1, A2/B2, A3/B3. Use the same cases and budgets unless that setting is
   the declared intervention. Record any deviations.

Three trials are a modest project-level consistency check, not a statistical
power calculation. More trials require a stated reason. Temperature zero is
a setting to record, not a reproducibility guarantee.

Keep scorer, labels and fixtures unchanged between A and B. If criteria are
wrong, version the correction and re-score both saved outputs under that
new version; retain the original scores.

Existing Qwen-versus-Llama results used four runs versus one and are
exploratory. This protocol does not retroactively turn them into a balanced
comparison.

## 6. 🚦 Decision rule for an improvement claim

For a new fixed-set comparison, call a candidate an **accepted fixed-set
improvement under P3-EVAL-1.0** only if all gates hold:

| Gate | Requirement |
| --- | --- |
| G0: Comparable experiment | Frozen cases/labels/scorer, intended intervention identified, complete paired trials and auditable evidence |
| G1: Critical readiness behavior | Zero erroneous-ready events in every candidate trial; correct review behavior for the specified missing/stale cases |
| G2: Reliability | Zero candidate invocation/output errors across planned trials |
| G3: Primary improvement | More strict passes across paired trials than baseline, reported as counts and percentage-point change |
| G4: Regression check | No baseline-pass to candidate-fail/error transition for any matched case/trial |

If a candidate fixes a critical event but does not improve strict passes,
report that specific fix. If it improves totals but regresses on a previously
passing case, report a tradeoff rather than an accepted improvement.
No-change results and unsuccessful candidates remain part of the record.

These are acceptance rules for this learning study, not a certification or a
production release gate. Improved fixed-set scores do not establish
generalization, statistical significance or engineering-efficiency gains.

For a research claim beyond regression checks, freeze additional held-out
cases and independently reviewed labels before candidate testing. Do not
rename the six already-inspected synthetic BRI cases as a held-out dataset.

## 7. ⏱️ Efficiency is a secondary measurement

Correctness and critical readiness behavior take priority over speed.

Record elapsed time and available usage metadata for every attempt, including
failures. Show quality, error count and latency together. For sufficient
samples, report median and empirical nearest-rank p95, defined as sorted
observation at rank ceil(0.95 × n), with n and warm/cold conditions disclosed.
Small-sample p95 is descriptive only.

Separate model loading, whole-invocation latency and any human review time
when those measurements are available. Do not infer missing fields.
Fewer tokens or shorter time cannot offset an erroneous-ready event.
Cross-tokenizer token counts and uncontrolled hardware/loading times do not
establish a fair cost or speed advantage.

## 8. 📌 Historical anchor, preserved as originally scored

| Existing result | Evidence boundary |
| --- | --- |
| Execution suite: 4/4 | Saved traces inspected; not comprehensive final-answer semantic testing |
| Qwen calibration: 7/8 in each of four runs | Eight reused authored fixtures; one repeated false negative |
| Llama calibration: 6/8 in one run | Exploratory comparison with unequal repetition |
| Synthetic BRI: 4/6 strict passes | Six authored cases; zero output errors |
| BRI category / readiness: 5/6 each | The stale-build case was incorrect on both |
| BRI erroneous-ready: 1 | Stale build from commit 2222222 accepted for target 1111111 |
| BRI citation coverage flags: 5/6 historically | Includes the missing-evidence empty-set true flag; applicability-aware coverage is 4/5 mandatory-citation cases |

The last row is a labeled diagnostic interpretation of the preserved audit,
not a replacement for its original fields. The missing detail citation and
stale-build error stay in the baseline.

Evidence:
[BRI audit](bri-pilot-verification-20261109.md),
[judge audit](calibration-verification-20261109.md),
[repeat audit](calibration-repeats-20261109.md),
[model comparison](judge-model-comparison-20261109.md).

## 9. 📝 Required comparison record

Use this structure before any new model calls:

```text
Protocol: P3-EVAL-1.0
Question and intended intervention:
Suite version / fixture hash / scorer version:
Development or held-out cases:
Baseline commit / candidate commit:
Models and digests / prompts / generation settings:
Hardware / packages / warm-cold condition:
Planned trials: 3 per configuration; paired order fixed
Timeout / retry policy:
Primary metric: strict passes / all planned cases
Critical metric: erroneous-ready count
Secondary metrics: component checks, errors, latency, usage
Regression rule: zero observed pass-to-fail/error transitions
Known missing metadata or limitations:
```

After running, append per-trial results, paired regressions, every critical
event, error details, raw report paths/hashes and an interpretation limited to
the evidence.

## 10. 🟢 Status and next action

Evaluation criteria are now established as a documented, versioned protocol.
No historical model score has been changed and no new success is claimed.

For the Final report, use the historical audits as observed results and this
protocol as the prospective comparison method. Additional experiments are
needed only for a specifically scoped new improvement claim.

Automated enforcement of the full comparison manifest, acceptance gates and
applicability-aware aggregate metrics is not yet implemented in the runners.
Any such implementation must be separately tested and identified by version.
