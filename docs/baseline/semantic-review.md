# Semantic review of the working catalogue

This is a maintainer cross-check against the pinned eLIMS sources and condensed sessions. Independent review remains open. Scope a claim by product, activity, candidate, evaluator, fixture and policy revision before considering evidence reuse.

## Overlap and distinct failure conditions

| Related controls | How to assess them |
|---|---|
| EF-SEC-001, EF-NORM-S3-07-01, EF-SEC-012 | Count isolation once for the same surfaces. Broker authorization needs its own expired and foreign grant checks. |
| EF-ASR-001, EF-NORM-S3-12-01, EF-NORM-S7-19-01, EF-PUB-001 | Share a tampered-oracle fixture. Independently verify which privileged code ran. |
| EF-REC-001, EF-NORM-S3-17-01, EF-REC-004, EF-REC-006, EF-REC-007 | A lost receipt requires reconciliation. Resume keeps the same attempt and skips recorded effects. Explicit retry increments once and permits a needed operation in the new attempt. |
| EF-RUN-001, EF-NORM-S4-06-01, EF-RUN-006, EF-MET-006 | Measure premium overlap across the coordination scope, active eLIMS leaves and Chapter 6 verifier order separately. One serial trace cannot prove all three. |
| EF-NORM-S4-21-01, EF-NORM-S6-05-01 | Share state snapshots only when the same Doctor invocation covers runtime and installation. A repair is a separate governed action. |
| EF-NORM-S6-24-01, EF-NORM-S4-23-01, EF-AI-001 | Passive collection cannot initiate spending. Human initiation alone supplies no comparative run data. |
| EF-NORM-S5-17-01, EF-NORM-S7-26-01, EF-NORM-S7-43-01 | Distinguish standalone installation, source ownership and independent release. None implies repository authorization. |
| EF-NORM-S2-13-01, EF-NORM-S6-15-01, EF-NORM-S7-58-01 | Graph symmetry, interface navigation and many-to-many acceptance coverage need distinct observations. |

Report each applicable requirement's verdict and separately count unique evidence identities. Never infer a second independent observation from a second ID.

## Control cases retained from SPEC-003

- D-1 and D-5 bind EF-REC-008 and EF-REC-006/007. Test artifact expiry, a torn final event and a receipt lost after a remote effect separately.
- D-2 and D-3 bind EF-SEC-001, EF-PUB-004 and EF-SEC-014. Distinguish the read-only session token from automation authority. R04 still holds model access. The three temporary CC-302-01 exceptions expire as delivery, planning and feature jobs migrate. Require zero remaining exceptions for activation.
- D-4 binds EF-SEC-003/006 and EF-GOV-009. Evaluate write scope first. Within scope, only declared owner-approved infrastructure lifts the protected-path block. Derived risk never grants write authority. Distinguish checker settings from unrelated project metadata in the same file.
- For each profile below, compare the anchored tree before and after the session. Exercise an allowed edit where possible and an out-of-scope edit. Require a blocked verdict naming all offending paths. Independent reviewer edits also invalidate the review. All session profiles have read-only GitHub credentials. Planning publication is outside this table.

| Profile | Write scope | GitHub credential in the session |
| --- | --- | --- |
| Analyst | `docs/product/**`, `docs/specifications/**`, `docs/decisions/**` | Read-only |
| Implementer | Leaf ownership paths and tests | Read-only |
| Independent reviewer | None | Read-only |
| Verification runner | Its receipt section file | Read-only |
| Security reviewer | Its receipt section file | Read-only |
| System validator | Its receipt section file | Read-only |
| Electronics specialist | `hardware/**` and its receipt section file | Read-only |
| Documentation writer | `docs/**` and package READMEs | Read-only |

## Evidence still needed

| Source assumption | Observation and consequence |
|---|---|
| Wave A credential and branch assumptions | Verify legacy permission scope and both branch rule sets against effective controls. Historical owner statements cannot establish the current state. Hold affected publication. |
| Wave A session reads | Demonstrate required issue, code and plan reads alongside denied writes. Missing reads require narrower access review, never automatic write elevation. |
| Wave B model selection | Compare skill override with requested and actual model in the same run. Hold attribution claims until precedence is observed. |
| Wave C invocation | CC-319-01/02 require a recorded real result. An observed bypass can satisfy the observation requirement while leaving the runtime control ineffective. Retain the static rule and report the finding. No paid suite is authorized. |

## Human acceptance granularity

PRD-003 retains human acceptance for leaves because of security. SPEC-003 retains it for declared infrastructure. ISSUE-PLAN-003 assigns human acceptance once to the feature PR and keeps the critical package profile. All 26 published Human gate fields specify feature acceptance via `/accept`. The plan describes scheduling. It does not prove an authenticated action covers each exact revision.

### R13 — placement resolved, evidence pending

At eLIMS 77522f62c591793031af76857e43702f616854c5, ISSUE-PLAN-003 declares feature delivery and the critical package profile. Static inspection of policy 1.8.0 resolves where the gate belongs. Keep one human acceptance on the feature pull request. Each leaf retains its evidence obligations. Feature mode moves Chapter 8 to the feature and leaves Chapters 5–7 on each leaf. A separate leaf-mode plan would evaluate Chapter 8 on the leaf.

| Pinned source under .claude/skills/sw-factory/skills/shared/ | Finding |
|---|---|
| workflow_policy.py lines 260–289 | The package contract, a sensitive package factor or any leaf requiring human acceptance is sufficient. Lighter leaf profiles cannot lower the critical package gate. |
| scripts/afk_feature.py lines 103–133 | The runner resolves leaves, collects risk, profile and factors, then evaluates the package before preparing acceptance. Preparation is distinct from acceptance. |
| scripts/merge_readiness.py lines 35–55 and 98–133 | The assessor checks receipt fields, policy, issue, exact commit, scenario results, observed head and readiness. These checks alone establish neither authenticated actor provenance nor completeness of the leaf list. |

For the feature review, reconcile the approved plan inventory with integrated leaf revisions, their effective risks and evidence. Verify that the authenticated owner action covers the exact final candidate. Reject missing leaves, mismatched evidence, stale heads, untrusted actor claims and missing required scenarios. Reassess after integration changes. A prior plan approval cannot supply this action. Before protected edits, separately require owner-approved infrastructure scope and paths bound to the plan revision. No additional human ceremony is inferred.

### R12 — waiver boundary

Policy 1.8.0 can omit human acceptance for medium risk with a light profile and no sensitive factor. The pinned readiness assessor blocks automatic waiver outside low-risk trivial or standard changes. Preserve that stricter outcome pending alignment. Even a low-risk profile cannot override a required factor or the critical feature gate. This discrepancy does not alter ISSUE-PLAN-003 gate placement.
