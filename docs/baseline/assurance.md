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
