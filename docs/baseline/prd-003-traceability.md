# PRD-003 reconciliation

Pinned eLIMS source: 77522f62c591793031af76857e43702f616854c5. Approved frontmatter; body approval wording is pending. Preserve both facts. All mappings provisional and unassessed; source priority and scope retained.

The table lists all 63 direct PR and QE associations in the [catalogue](requirements.json) at this review. Follow the [index](traceability.json) in either direction. An association identifies a related control. Detailed checks may also draw on [SPEC-003](https://github.com/FabienMeyer/elims/blob/77522f62c591793031af76857e43702f616854c5/docs/specifications/approved/SPEC-003-software-factory-v2.md) and the [issue plan](elims-qualification.json). Source priority and qualification status remain separate.

| Source | Obligation | Priority or threshold | Proposed EF mappings |
|---|---|---|---|
| PR-1 | A model-controlled session has no credential that can change GitHub state. | Must | EF-SEC-001, EF-SEC-002, EF-SEC-016 |
| PR-2 | A privileged workflow step runs only harness code from the trusted base, never from the candidate. | Must | EF-PUB-001, EF-PUB-004 |
| PR-3 | An approval or acceptance is valid only when it links an authenticated action of an authorized human to the content it approves. | Must | EF-GOV-001, EF-GOV-002, EF-GOV-005, EF-GOV-007 |
| PR-4 | A session that changes a protected path outside its write scope stops with a blocked verdict. | Must | EF-SEC-003, EF-ASR-002, EF-SEC-006, EF-GOV-009 |
| PR-5 | The workflow profile and the acceptance gate use the stricter of the declared risk and the risk derived from the changed files. | Must | EF-GOV-003 |
| PR-6 | Automation acts only on notes and answers from authorized identities, and logs and evidence contain no secrets. | Must | EF-GOV-004, EF-SEC-004, EF-SEC-005, EF-SEC-007, EF-SEC-011, EF-GOV-008 |
| PR-7 | Each run records the runtime, model, effort, plugin, and policy versions, and production runs use a pinned runtime. | Must | EF-RUN-002, EF-RUN-003, EF-REC-012 |
| PR-8 | Each session ends in one explicit, classified state, and every stopped leaf, including a failed merge, shows its reason and the Blocked status. | Must | EF-RUN-004, EF-RUN-005, EF-REC-002, EF-REC-005, EF-MET-003, EF-REC-011, EF-RUN-010 |
| PR-9 | An interrupted delivery resumes from durable state without loss of completed chapter work or repetition of mutations. | Must | EF-REC-001, EF-REC-003, EF-REC-004, EF-REC-006, EF-REC-007, EF-REC-008, EF-REC-009, EF-REC-010, EF-REC-013 |
| PR-10 | Skill, agent, and command definitions pass automatic validation that includes negative cases. | Must | EF-MET-001, EF-MET-002, EF-MET-004, EF-MET-007 |
| PR-11 | Each run produces per-agent records and a summary with the critical path, time per chapter, correction loops, and human interventions. | Should | EF-OPS-001, EF-OPS-002, EF-OPS-004 |
| PR-12 | Every gate, permission, and recovery rule has a deterministic regression case that runs in CI without model calls. | Should | EF-ASR-003 |
| PR-13 | Model and effort assignments change only with recorded cost and quality data from real runs. | Could | EF-AI-001 |
| QE-1 | No regression | Existing plugin tests and deterministic evals pass on every merge | EF-ASR-006 |
| QE-2 | Violations are blocked | 100% of the permission-violation, gate-bypass, prompt-injection, and stale-evidence regression cases block | EF-ASR-005 |
| QE-3 | Independent validation | The harness from the base commit validates each candidate harness change | EF-ASR-001, EF-PUB-001, EF-ASR-007, EF-ASR-008 |
| QE-4 | Reversible | Each package reverts in one merge, and each flag off restores current behavior | EF-MIG-002, EF-MIG-003 |
| QE-5 | Sequential delivery | `ELIMS_MAX_PARALLEL` stays 1 and Chapter 6 verifiers run in order | EF-RUN-006, EF-MET-003, EF-MET-006 |
| QE-6 | No added token use | New checks make no model calls; no paid evaluation runs are added | EF-AI-002, EF-ASR-003 |
| QE-7 | Command compatibility | Existing slash commands keep working or have an alias | EF-MET-005 |
| QE-8 | Low overhead | Deterministic post-session checks add at most 2 minutes to a chapter | EF-ASR-004 |

Scope: eLIMS hardening retains sequential leaves and Chapter 6, no new paid evaluation runs, no product changes, existing CLI and Python harness. Retain evidence for each critical leaf and apply the [single feature acceptance decision](semantic-review.md#human-acceptance-granularity) to the complete candidate. General Factory profiles do not supersede these constraints. Existing token optimization work is retained. The approved PRD size exception is local to this PRD. QE-4 rollback compatibility must not reactivate unsafe publication.
