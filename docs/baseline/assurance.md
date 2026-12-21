# Acceptance and qualification
Source obligation → atomic requirement → verification specification → evidence → qualification → acceptance → release authorization. Many-to-many links; exact revision, evaluator, fixture digest, environment, authenticated producer, classification, integrity and validity dependencies. Verdict pass/fail/inconclusive/error/invalid; only valid pass satisfies mandatory gate. No aggregate score compensates for security. Mandatory invariants not waivable. Q0 baseline Q1 contract Q2 verification Q3 security/capability Q4 operational Q5 product Q6 release authority Q7 activation. Distinct from milestones.

Verification: unit/property, contracts, integration, protected positive and negative controls, fault injection, adversarial, benchmarks, representative user tasks and real consumer qualification. Candidate cannot alter oracle. Historical fixtures policy 1.5.0 vs 1.8.0 weak reasons; align and assert intended cause plus valid companion. Fresh Ch6/8 checks; candidate-bound Ch5 reuse only. Recovery tests worker loss, torn journal, lease fencing, uncertain remote effects, revocation, budget exhaustion, backup restore. Reconcile before retry; no exactly-once claim. Confidentiality tests synthetic ghp_, github_pat_, sk-ant- patterns, split chunks, idempotence, benign preservation, all sinks, cancellation and independent final scan. No real credentials in offline tests.

AI qualification M0 registered M1 functional M2 evaluated M3 qualified scoped M4 operational. Profile binds model adapter prompt tools environment language and activity. Replay not live qualification. Document fixtures native/scanned/two-column/tables/equations/engineering/French/English/malformed/adversarial. Proposed targets (not measured or normative): 100% mandatory security fixtures and anchors, zero unauthorized disclosure and undetected critical numeric errors in fixtures, native character accuracy >=99% suitable fixtures, Recall@10 >=90% labeled benchmark, compatible cache reuse 100%, comprehensive corpus disposition. Evaluate extraction, structure, retrieval, coverage, citation entailment separately. Performance AC27 preserved; cost per accepted outcome includes failures/rework/human effort. No accepted outcomes means undefined ratio.

Release package: immutable artifact/source/dependency digests, requirements baseline, protected evidence, security/performance/consumer/compatibility results, license inventory, operations, authorization and rollback. Reassess affected qualification on change; hold invalidated capabilities. Research app needs representative user acceptance and source uncertainty; SDK independent install; Factory two independent consumers and applicable GUI scope subject to reconciliation. No qualification claimed.

## Finding the evidence for a claim

Use [qualification profiles](qualification.json) with the [graph](traceability.json). Select the product and claimed version. Determine applicability from the historical obligations, product scope and [roadmap](roadmap.md). The focus lists highlight discriminating checks. They do not replace the full inventory. Each V identifier has one primary Q category for retrieval. Other evidence types remain applicable. For example AC-27 maps through EF-ASR-004 to V-ASR-004 and Q2. Its manifest timing still needs the operational context of the exact measured run.

| Primary category | Planned checks |
|---|---:|
| Q0 Baseline | 28 |
| Q1 Contract | 39 |
| Q2 Verification | 51 |
| Q3 Security and capability | 98 |
| Q4 Operations | 75 |
| Q5 Product acceptance | 17 |
| Q6 Release authority | 6 |
| Q7 Activation | 4 |

Use Q0–Q5 to organize baseline, contract, verification, security, operations and product evidence. Q6 requires a distinct authorized release decision bound to immutable content. Q7 requires separate authorization for a specific environment and capability. A passed check of an authorization rule does not authorize the action. Hold the affected claim when any mandatory check is missing, stale, invalid or unsuccessful. No Q assignment changes an EF scope or a historical priority.

## Recording and reassessing an observation

Use these fields for a proposed evidence record. Keep actual restricted evidence in the appropriate protected store. This baseline contains no execution receipts.

| Record | Information to retain |
|---|---|
| Claim | Product, capability, environment, applicable profile, candidate revision, policy and baseline versions |
| Obligation | Source, EF and V identifiers, applicability, expected result, required evidence types and authorized exception if permitted |
| Observation | Actual result, run and attempt, timestamps, authenticated producer, trusted evaluator revision, fixture digest and commands |
| Evidence | Immutable references, integrity checks, classification, access limits, retention and upstream dependencies |
| Assessment | Verdict, reason, reviewer, assessed scope, validity conditions and affected downstream decisions |

Record a missing observation as a coverage gap. Reserve fail for an observed violation, error for evaluation failure, inconclusive for insufficient observations and invalid for unusable evidence. A pass applies only within its assessed scope. Count checks once per claim even when several artifacts support them. Report missing mandatory IDs explicitly. Do not count an approved exclusion as a pass.

### Reassessment examples

| Change | Affected decision | What must be shown again |
|---|---|---|
| eLIMS integration head changes after feature acceptance | Q5 acceptance and any dependent release | Reconcile leaf revisions, re-evaluate impacted checks and bind human acceptance to the new candidate under R13 |
| Parser or extraction configuration changes | SDK anchors, coverage and dependent research claims | Recompute affected extractions and citations. Preserve prior analyses as historical snapshots |
| Consumer changes its Factory pin | G5 and G6 two-consumer claim | Re-establish an identical immutable pin across the two independent projects with compatibility and isolation evidence |
| Release artifact rebuilt from unchanged source | Q6 publication decision | Compare artifact digests. A different digest needs fresh integrity and authorization review |
| Operating permissions revoked after release | Q7 activation or continued operation | Suspend affected authority, reconcile uncertain effects and demonstrate effective permissions before resumption |

Retain a prior observation only when its recorded dependencies and scope remain valid and the source contract permits reuse. The eLIMS Chapter 6 and Chapter 8 freshness rules still apply.

## Measurement conventions for R11

The [benchmark definitions](benchmark.json) propose how to calculate the SDK and outcome indicators above. The examples are synthetic arithmetic checks. No corpus, threshold approval or model qualification is implied. A null target requests reporting only. The source requirements for eLIMS AC-27 and AC-35 remain unchanged.

Each term is [numerator, denominator]. For ratio, divide the two numbers. For complement, subtract that ratio from one. For macro, average the individual query ratios equally. For count, report the event count with the exposure population alongside it. An empty population gives an undefined result, represented by null, even for a zero-event target. Remove queries with no labeled relevant units from the recall population only after recording them in a separate unanswerable cohort. Unknown labels are a coverage gap. Compare full precision values before display rounding.

For example, retrieving one of one and eight of ten relevant units gives mean Recall@10 of 90%. Pooling the counts would give 9/11 and answer a different question. Freeze reference unit boundaries before chunking. Keep the first ten ranked positions intact and count each reference unit once per query. For native text, use the same declared Unicode normalization and line-ending convention on both sides. Preserve accents, decimal punctuation, signs and units. Report language, layout and format separately before any overall score.

A score can coexist with a failed control. A supported quotation can be stale. A perfectly accounted corpus can contain failures. An empty security suite cannot demonstrate zero disclosure. Retain all mandatory missing cases and invalid observations in the coverage report.

## AI profile evidence by stage

These proposed review criteria refine EF-NORM-S7-65-01. M describes the execution profile. Q classifies evidence for a claim. G routes milestone review. A model stage cannot authorize provider access, expenditure, release or activation.

| Stage | Minimum record to review | Limit on the claim |
|---|---|---|
| M0 registered | Model identity, adapter and prompt revisions, tool permissions, environment, languages, activity and data restrictions | Identity recorded only |
| M1 functional | Controlled input and output examples, schema validation, refusal and timeout behavior | A replay supports only the behavior actually exercised |
| M2 evaluated | Frozen paired tasks, reference labels, held-out results, failure reasons, latency, resources and cost by cohort | Record untested live behavior and missing charges explicitly |
| M3 qualified for scope | Independent review of the exact profile, mandatory controls, suitability and applicable live evidence | Name allowed activities, languages, tools and environments. Hold any unsupported extension |
| M4 operational | Current environment evidence, budget enforcement, monitoring, suspension and recovery records with separate authority | Restrict use to the authorized deployment. Reassess after drift or revocation |

### Comparing two profiles

Freeze task IDs, difficulty, language, authority, input revisions, acceptance rules and resource ceilings before comparison. Use the same task set for both profiles. Record attempts, completions, invalid results, accepted outcomes and rejection reasons. Report elapsed time from admission to final disposition including retries, with queue time and human effort separately identified. Report usage by unit and currency, separating observed, estimated and unavailable values. Compare cost per accepted outcome alongside the acceptance fraction to expose selective failure.

For a proposed model or effort change, keep recorded real-run cost and quality evidence under EF-AI-001. Offline examples cannot satisfy that obligation. Do not schedule additional paid evaluations under the eLIMS hardening scope. Changes to model, adapter, prompt, tool set, environment, language or activity require a recorded impact review before reusing qualification. For example, a French extraction profile cannot establish English research synthesis capability.

### Corpus readiness

Record a stable item identifier, authorized usage, source revision, language, layout, native or scanned origin, expected anchors, structural labels, critical numeric fields and independent annotation review. Separate tuning and evaluation items by source family, including translated or reformatted duplicates. Freeze the split and record exclusions before scoring. Include malformed and adversarial items with expected safe outcomes. Preserve the lexical baseline when evaluating a hybrid extension.

R11 remains open until a representative corpus, applicable acceptance levels and task coverage are agreed. No private source material or live provider results are included here.
