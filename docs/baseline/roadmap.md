# Capability roadmap

Proposed review allocation. The [independent G0 review](verification.md#independent-g0-review) is favorable at 998fa40. The owner [accepted G0](verification.md#g0-documentary-acceptance) for the reviewed revision. Later milestones remain open. Review the requirements indexed under each G number plus applicable inherited controls. An early review of a plan does not require implementation at G0. Authorize execution separately for every track. No date or capacity commitment.

| Milestone | Entry or dependency | Exit evidence | Hold when |
|---|---|---|---|
| G0 baseline | Pinned GitHub reference and recorded historical limitations | Reconciled dispositions, resolved applicable conflicts, independent review of sources, checks and links | Unresolved baseline conflict or missing independent review of the pinned scope |
| G1 secure reference | G0 and bounded eLIMS authority, starting with #142 | Track A dependencies, protected evaluation, redaction across all sinks, identity, isolation, recovery and applicable AC/OC evidence | Any unsafe job, unverified effective access, stale result or failed mandatory control or any confirmed QE-8 overrun, including outside the typical sample |
| G2 first extraction | Applicable G1 trust and recovery controls, rights and component authorization | Independent contract fixtures, ownership ledger, pinned consumer cutover and rollback | Duplicate authority, incompatible pin or unknown rights |
| G3 Essential candidate | G2 and qualified local execution | End-to-end governed leaf, CLI service parity for applicable UI, diagnostics, restore and first consumer evidence | Missing profile scope, unsafe recovery or unresolved GUI minimum for the claim |
| G4 standalone SDK | Independent scope, rights, corpus and authorization after applicable G0 review | Clean API/CLI install, multilingual native PDF anchors, cache isolation, lexical retrieval, coverage and failure reports | Unqualified format, missing representative corpus or unresolved threshold |
| G5 second consumer | G3 and independent project access | Same immutable pin in two real projects, no core edits, private state isolation and serialized premium use | SDK-only use or two copies of one project |
| G6 Essential release | G3 and G5, current applicable Q1–Q5 | Protected release package, verified rights, rollback, human acceptance and Q6 authorization | Missing evidence or authority. Q7 remains separate |
| G7 expansion | Research integration depends on G4. Complete depends on applicable Essential capabilities. Remote access needs its own security profile | Independent task studies, capability-specific qualification and separate product decisions | Missing representative users, model permissions or operational controls |

Track A retains priority and one active leaf. Track C need not wait for G2 or G3. Research discovery can precede SDK integration. Apply the release controls of G6 independently to other products without imposing the Factory consumer count on standalone SDK delivery. Keep [leaf scheduling](migration.md) separate from product milestones.

## Decision record for each assessment

Record product, profile, requirement and check IDs, source and candidate digests, evaluator and fixture revisions, environment, producer identity, evidence references, classification, dependency validity and verdict. Attach separate records for qualification, human acceptance, release and activation. Invalidate affected descendants on change. Report applicable, passed, failed, missing, invalid, inconclusive and error counts by scope. Record exclusions with rationale. A missing mandatory result holds the gate.

Q0 reviews the baseline. Q1 checks contracts, Q2 behavior, Q3 security and capability, Q4 operations, Q5 user and consumer acceptance, Q6 release authority and Q7 activation. M0–M4 in [assurance](assurance.md) concern model profiles only. Preserve a positive companion for every negative test and verify the intended failure cause.

## G1 and release evidence refinements

For the existing #142 merge, reconcile [output ownership and verification](redaction-review.md) under R08. Use the [qualification decision](g1-reference-review.md#qualification-revision-for-issue-301) and the dependency review below before considering successors. A shared filtering utility alone cannot close the leaf. At G2 demonstrate the prior consumer pin can be restored. At G3 include interrupted setup, governed recovery and credential-free documentation previews. At G6 bind the release documentation to its approved digest and retain a separate restoration result. Review the [audit coverage table](v03-audit-traceability.md) for applicable controls.

## Reading the dependency model

[Structured roadmap](roadmap.json) separates predecessor reviews from open items. A predecessor directs the reviewer to the applicable evidence. For example G2 needs the relevant trust and recovery results from G1. G4 follows applicable G0 review independently of G2 and G3. Read G7 by claim. The combined list is not a single release checklist.

| First review | EF records | Direct reconciliation items |
|---|---:|---|
| G0 | 30 | R01, R12 |
| G1 | 114 | R04, R05, R06, R07, R08, R12, R13 |
| G2 | 18 | R10, R12 |
| G3 | 108 | R02, R03, R09, R11, R12 |
| G4 | 28 | R10, R11, R12 |
| G5 | 2 | R12 |
| G6 | 8 | R03, R12 |
| G7 | 10 | R11, R12 |

R01 records the resolved choice of sources. Its presence in the G0 row preserves traceability. Unavailable originals do not block G0. Independent review remains required.

The allocation covers 318 records once. It does not count passes. Review earlier results for continued validity and apply later controls early when a product already claims the capability. For example G5 reviews the two-consumer demonstration behind R03 at G6 and inherits the premium coordination constraints from G3. R12 governs exception handling across all milestones. Its presence does not require requesting a waiver.

G7 has six claim-specific routes. Hybrid retrieval belongs to SDK and knowledge capabilities. Its evaluation does not gate the lexical SDK baseline. Remote access, independent applications and user studies inherit their own applicable product controls. Empty predecessor lists convey no authorization. Complete expansion still needs scoped requirements before a readiness claim.

## Essential review boundaries

The [audit](../audits/2026-12-17-factory-v0.3-audit.md) sections 3, 6 and 10 support a read-only Observe capability. The proposed tasks below make R03 testable without deciding the minimum GUI release scope. S6-16 and S6-17 describe separately governed capabilities. A visible approval request gives the viewer no approval authority.

| Claim | Proposed demonstration | Hold the claim if |
|---|---|---|
| G3 governed loop | Follow a leaf from intake through its evidence and disposition. Compare equivalent CLI and local web queries using the same project, service version and principal. | The projection disagrees with authoritative state or the candidate cannot identify the revision shown. |
| Observe | Locate a blocked leaf, its reason, dependency, evidence and freshness on desktop and tablet. Disconnect, reconnect and revoke project access. | A stale result appears current, a previous project remains visible after revocation, or the viewer can mutate state. |
| Optional operator actions | If claimed, route the typed request through a trusted service. Compare a valid event with an expired grant and changed target. | A direct state write, stale decision or inherited viewer privilege is accepted. |
| G5 independent adoption | Compare two distinct real projects using the same immutable Factory release candidate. Review integration changes, data boundaries and contention under R09. | The second consumer is a copy, uses only the SDK, needs a core edit or has a different pin. |
| G6 release | Confirm the approved GUI scope, current two-consumer evidence, rights, documentation and rollback. Obtain the separate release decision. | Any applicable boundary remains unassessed. Release approval alone cannot activate remote access or a workflow. |

For each consumer retain an authorized project reference, product role, candidate digest, integration revision, configuration provenance, contract version, isolated workspace, storage and credential evidence, exercised task, acceptance record and rollback pin. Use redacted references in shared records. Compare both consumers against the same artifact and collect a joint contention trace. An isolated trial in each project cannot show contention. The project owner retains responsibility for project-specific system and physical acceptance.

## G1 dependency and acceptance review

At [baseline 9e274f9](https://github.com/FabienMeyer/engineering-factory/tree/9e274f9ee94b11a48dd05fec8624a5ba7b6e524a/docs/baseline), the [leaf matrix](elims-qualification.json) matched all 26 open eLIMS tickets from #142 through #167 by number, embedded ISSUE identifier and title. The 89 unchecked completion statements matched in order. The 46 directed dependencies matched as sets. Removing leaves whose predecessors were already accounted for exhausted the graph without a cycle.

| Dependency scope | Published tickets | Review consequence |
| --- | --- | --- |
| Redaction root | [#142](https://github.com/FabienMeyer/elims/issues/142) | Assess the existing merge at the pinned revision against CC-301-01 through CC-301-04. |
| Three immediate successors | #143, #144, #156 | Each names ISSUE-301 directly. #156 also requires ISSUE-312 and ISSUE-314. |
| Nineteen further descendants | #145–155, #157, #161–167 | Each reaches ISSUE-301 through an intermediate dependency. |
| Separate root and two successors | [#158](https://github.com/FabienMeyer/elims/issues/158), [#159](https://github.com/FabienMeyer/elims/issues/159), [#160](https://github.com/FabienMeyer/elims/issues/160) | Review definition validation (AC-19, AC-20) before skill behavior (AC-22) and invocation restrictions (AC-34). Both successors require #158. |

The [definition and invocation review](spec-003-traceability.md#definition-and-invocation-review) maps the eight completion checks for #158–160 and separates AC-22 from the broader QE-5 ordering controls.

The two paths converge at [#167](https://github.com/FabienMeyer/elims/issues/167). Its six prerequisites are #152, #159, #160, #162, #165 and #166. It has no primary AC or OC. Retain its own completion checks and the whole-feature evidence review. Dependency independence grants no execution authority.

All 37 primary assignments and 17 support assignments matched the published criteria and the reverse criterion records. The [traceability index](traceability.json) matched the expected neighbors for every ISSUE and CC. Across 1,346 keys and 2,418 undirected links, every neighbor linked back and no neighbor list contained duplicates. Use the matrix for direction and role. These checks establish consistency of the references only.

The owner confirmed that Actions stays disabled. Hosted cancellation under R08 is deferred without waiver. The [R13 decision](g1-reference-review.md#r13-owner-approval-and-github-evidence) records owner approval. The feature receipt still needs to bind the final candidate to the complete evidence package. G1 remains open.

## First review by evidence category

Each cell counts distinct requirements assigned to the row for first review and to the column through their planned verification. Read the [category definitions and hold conditions](qualification.json) alongside these counts. For example, the G1 row includes one activation review. It grants no activation authority. A zero leaves applicable inherited controls in force.

| Review | Q0 | Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| G0 | 23 | 2 | 1 | 3 | 1 | 0 | 0 | 0 | 30 |
| G1 | 2 | 2 | 18 | 60 | 31 | 0 | 0 | 1 | 114 |
| G2 | 0 | 13 | 1 | 0 | 3 | 0 | 1 | 0 | 18 |
| G3 | 2 | 18 | 17 | 25 | 37 | 8 | 0 | 1 | 108 |
| G4 | 1 | 4 | 13 | 7 | 2 | 1 | 0 | 0 | 28 |
| G5 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 2 |
| G6 | 0 | 0 | 0 | 1 | 1 | 0 | 5 | 1 | 8 |
| G7 | 0 | 0 | 1 | 2 | 0 | 6 | 0 | 1 | 10 |
| Total | 28 | 39 | 51 | 98 | 75 | 17 | 6 | 4 | 318 |

See the [allocation check and owner criteria](verification.md#allocation-and-owner-criteria-review) for the join and the G1 cache evidence split.

## Controls reviewed at other milestones

For each [review item](roadmap.json), compare its milestones with the first review of each linked [requirement](requirements.json). Ten of 83 control links have a first review outside the item's milestone set. The following table accounts for all ten. A later review can inform an earlier decision about scope or evidence needed. It cannot supply a result in advance.

| Item and affected milestone | First review | Linked controls | Boundary to retain |
| --- | --- | --- | --- |
| R02 · G3 | G1 | EF-NORM-S3-05-01 | Apply the most restrictive permission when policies conflict. |
| R03 · G3/G6 | G5 | EF-NORM-S7-68-01, EF-NORM-S7-44-01 | Separate staged adoption from evidence of two independent consumers on the same pin. |
| R05 · G1 | G3 | EF-DEP-002 | A compatibility check does not demonstrate restoration after a failed installation upgrade. |
| R06 · G1 | G3 | EF-NORM-S6-16-01 | Preserve exact content binding when applying approval rules to the inbox. |
| R09 · G3 | G1 | EF-NORM-S3-16-01 | Check both suspension of new operations and reconciliation of in-flight effects. |
| R09 · G3 | G5 | EF-NORM-S7-68-01 | Keep one installation distinct from independent consumer qualification. |
| R10 · G2/G4 | G0 | EF-NORM-S7-38-01 | A repository plan still requires justification and authorization to create it. |
| R11 · G3/G4/G7 | G0 | EF-NORM-S7-49-01 | Reassess available capacity when operational scope changes. |
| R13 · G1 | G0 | EF-NORM-S7-55-01 | Feature acceptance and bounded implementation authority are separate decisions. |

At [79dda4a](https://github.com/FabienMeyer/engineering-factory/tree/79dda4abcf838df6ec475fa6f4c13c38e8799fee/docs/baseline), all 13 review items matched their [graph](traceability.json) neighbors in both directions across 83 control links and 24 milestone links. EF-NORM-S7-68-01 appears twice above because R03 and R09 use it for different decisions. No milestone allocation or closure status changed.
