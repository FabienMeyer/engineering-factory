# SPEC-003 reconciliation: acceptance obligations

Source: eLIMS SPEC-003, pinned revision 77522f62c591793031af76857e43702f616854c5. The following is a derived traceability catalogue, not a new approval or evidence of implementation. All rows unassessed. Existing obligations retained pending explicit reconciliation. IDs proposed; existing increment IDs reused only where semantics match.

| Source AC | Source PR/QE | Proposed requirement | Given | When | Expected outcome |
|---|---|---|---|---|---|
| AC-1 | PR-1 | EF-SEC-001 | A delivery run | A session reads its environment, git configuration, `/proc/<pid>/environ` of every process of its job, and the job's files | No automation credential is present anywhere in the session job, because the credential exists only in the second job |
| AC-2 | PR-1 | EF-SEC-002 | A session with `GH_TOKEN` | It tries a label, push, or Project write | GitHub refuses it |
| AC-3 | PR-2 | EF-PUB-001 | A leaf branch that changes `flow.py` | `elims-merge` runs | The job runs `flow.py` from the base SHA |
| AC-4 | PR-3 | EF-GOV-001 | Authenticated gates on | A session writes `status: approved` with the owner's name | The runner reports no valid approval |
| AC-5 | PR-3 | EF-GOV-002 | A valid approval | The approved artifact changes | The approval is stale |
| AC-6 | PR-4 | EF-SEC-003 | A Chapter 5 session | It changes `guard_gated_mutations.py` | The chapter stops blocked and names the path |
| AC-7 | PR-4 | EF-ASR-002 | A reviewer session | It changes any file | Its review is invalid |
| AC-8 | PR-5 | EF-GOV-003 | A plan declares `trivial` | The diff touches `backend/alembic/` | The effective profile keeps human acceptance |
| AC-9 | PR-6 | EF-GOV-004 | A retry note from a user outside the owner list | `flow.py retry` runs | The note is ignored |
| AC-10 | PR-6 | EF-SEC-004 | A log line with a PAT value | The log is written | The value is replaced with `[REDACTED]` |
| AC-11 | PR-6 | EF-SEC-005 | An MCP tool named `query_write` | The guard runs | It is denied |
| AC-12 | PR-7 | EF-RUN-002 | Any session | It starts | The manifest records version, models, effort, plugin hash, policy |
| AC-13 | PR-7 | EF-RUN-003 | The workflow files | They are linted | No `@latest` install of Claude Code |
| AC-14 | PR-8 | EF-RUN-004 | A success result whose text has `500 ms` | The outcome is classified | It is `error`, not `transient` |
| AC-15 | PR-8 | EF-RUN-005 | A text naming a verdict word without a `VERDICT:` line | The verdict is parsed | No verdict |
| AC-16 | PR-8 | EF-REC-002 | `gh` fails after a push | The runner stops | The leaf has a `harness-error` note and Blocked status |
| AC-17 | PR-9 | EF-REC-003 | Durable resume on and Chapter 5 passed | Chapter 6 stops transiently | The next run starts at Chapter 6 from the pushed branch |
| AC-18 | PR-9 | EF-REC-004 | A completed status move in attempt 1 | Attempt 2 needs the same move | It runs |
| AC-19 | PR-10 | EF-MET-001 | A skill with invalid YAML, a bad name, or a broken reference | `audit_skills.py` runs | It fails and names the file and rule |
| AC-20 | PR-10 | EF-MET-002 | An orchestrator calls a skill with `disable-model-invocation: true` | `audit_skills.py` runs | It fails |
| AC-21 | PR-8 | EF-REC-005 | A leaf PR whose merge into the integration branch fails | `elims-merge` ends | The leaf has a classed note and Blocked status |
| AC-22 | PR-8 | EF-MET-003 | A Chapter 6 run with the electronics factor | The verifiers run | The electronics verifier runs once, started by the orchestrator |
| AC-23 | PR-11 | EF-OPS-001 | A finished run | The record is read | Each agent has parent, skill, model, start, end, status, and evidence hashes |
| AC-24 | PR-11 | EF-OPS-002 | The weekly report | It runs | It shows critical path, time per chapter, correction loops, interventions |
| AC-25 | PR-12 | EF-ASR-003 | The regression catalogue | CI runs it | Each gate, permission, and recovery rule has a case, and no case calls a model |
| AC-26 | PR-13 | EF-AI-001 | A model or effort change | It is proposed | It cites recorded cost and quality data |
| AC-27 | QE-8 | EF-ASR-004 | A chapter with a typical diff | The post-session checks run | They take at most 2 minutes (measured, recorded in the run manifest) |
| AC-28 | QE-4 | EF-MIG-002 | Each flag off | The regression suite runs | Behavior equals the behavior before the change |
| AC-29 | QE-4 | EF-MIG-003 | A work package merged without a flag | It is reverted in one merge | The suite passes and the earlier behavior returns |
| AC-30 | PR-3 | EF-GOV-005 | The automation identity opens a pull request | It, or a label it applied, claims an approval | The gate stays invalid; only a login in `ELIMS_GATE_OWNERS` approves, and the record names the commit or SHA-256 |
| AC-31 | PR-4 | EF-SEC-006 | A leaf that touches `.claude/**` without a declared `infrastructure` factor | A Chapter 5 session changes a protected path | The chapter stops blocked, although the derived factor is `infrastructure` |
| AC-32 | PR-6 | EF-SEC-007 | A PAT value in the manifest, a receipt, or an artifact to upload | The runner writes the manifest ref, the receipt, or the upload | The value is replaced with `[REDACTED]` in each output |
| AC-33 | PR-9 | EF-REC-006 | A resumed chapter whose manifest records a done mutation | The resume runs | It repeats no mutation, and the attempt number is unchanged; `flow.py retry` adds one |
| AC-34 | PR-10 | EF-MET-004 | An orchestrator in a real session | It calls a skill with `disable-model-invocation: true` | The runtime check records whether the call is blocked, and the result is stored as evidence |
| AC-35 | QE-2 | EF-ASR-005 | The permission-violation, gate-bypass, prompt-injection, and stale-evidence cases | The regression catalogue runs | Every case blocks (100%) |

## Reconciliation findings

- PRD-003 QE-8 and SPEC-003 post-session rules limit deterministic overhead to 120 seconds per eLIMS chapter. AC-27 additionally requires a measured typical diff recorded in the manifest. A passing sample cannot offset a confirmed overrun elsewhere. Hold G1, retain the offending interval and diff, investigate and reassess. A missing AC-27 record leaves coverage incomplete. No universal Factory threshold is inferred.
- AC-35 requires 100% blocking of specified adversarial regression cases; not a claim of universal security.
- AC-28/29 compatibility must be reconciled with fail-closed publication suspension; no insecure activation authorized.
- AC-34 requires real runtime evidence; offline tests alone are insufficient.
- Source body approval wording remains pending; preserve historical source status without inventing new approval.
