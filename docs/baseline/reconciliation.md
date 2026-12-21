# Source reconciliation and open decisions

Baseline input 25dcc2c92431d030e2e3c75fae504eed405ee27e. The [v0.3 audit](../audits/2026-12-17-factory-v0.3-audit.md) reports archive SHA-256 b96bcbdd0e318cab09ee07c73437dd926885c35acaad609b1e00efd2c2f9b39a. The seven original members and verbatim session records were unavailable for this comparison. Preserve the 14 strategic decisions separately from the 18 proposed FRs. Sixteen partial and two absent are historical observations only.

Pinned eLIMS inputs at 77522f62c591793031af76857e43702f616854c5 are PRD-003, SPEC-003, ADR-003 and ISSUE-PLAN-003. Paths are the audit's prd, spec, adr and plan references. PRD and SPEC frontmatter say approved and ADR says accepted. Body footers retain pending wording. Plan attribution, definition reviews and named comments cannot authenticate candidate acceptance. Preserve these records and the PRD-local size exception.

All mapped PR/QE, AC, OC and ADR obligations are retained within source scope. Existing priorities remain in the PRD table. No supersession is recorded. The source documents govern details such as full risk rules, execution profiles, event fields and retry classification. Catalogue summaries cannot relax those details.

| Review item | Current disposition | Evidence or decision needed to close |
|---|---|---|
| R01 source fidelity · G0 | Resolved by owner decision with historical limitations | Use the pinned GitHub reference below. Independent G0 review remains separate |
| R02 FR-005 · G3 | Mandatory restrictions prevail. Hold ambiguous settings | Confirm permitted overrides, precedence and unset semantics against the [configuration cases](architecture.md#configuration-and-admission-review) |
| R03 FR-009/014 · G3/G6 | CLI first, Observe read-only, Essential candidate distinct from release | Review [Observe tasks and consumer evidence](roadmap.md#essential-review-boundaries). Confirm minimum GUI functions and demonstrate two independent Factory consumers for release |
| R04 ADR-003.1–3 · G1 | Model OAuth isolation unresolved. No credential-bearing candidate execution | Owner disposition on residual exposure plus qualified isolation, effective identity, revocation and protection evidence |
| R05 AC-28/29 and QE-4 · G1 | Test legacy behavior under containment. Keep unsafe publication suspended | Record any unavoidable compatibility difference and obtain explicit owner resolution before claiming equivalence |
| R06 AC-4/5/30 · G1 | Preserve legacy records. Warning mode supplies no new authenticated acceptance | Verify actor, event, digest, scope and stale rejection. Resolve legacy activation conflicts explicitly |
| R07 AC-27/35 · G1 | SPEC performance overrides brief omission. Enforce QE-8 ≤120 s per chapter including non-typical diffs and 100% blocking of named cases | Define representative diff and fixture inventory, collect manifest timing and protected results. No aggregate compensation |
| R08 OC-1/2 and #142 · G1 | Include all sinks and cancellation paths, no privileged cache or session saves | Review [merged evidence and scope](g1-reference-review.md), recheck containment and require bounded authority before any further change |
| R09 FR-007/013 · G3 | Serialize premium within authorized scope. No automatic improvement initiation | Confirm cross-installation scope and retain [contention, settlement and fallback evidence](architecture.md#configuration-and-admission-review) |
| R10 rights · G2/G4 | [Both pinned root licenses and plugin metadata](migration.md#g2-candidate-record) indicate MIT. Exact distribution inventory remains open | Review component rights, attribution, redistribution and repository authority |
| R11 operational scope · G3/G4/G7 | No invented targets or delivery dates | Qualify platforms, agree [recovery objectives](assurance.md#recovery-evidence-and-measurement), benchmark corpus, research tasks and capacity. Review [proposed measures](benchmark.json) and [profile evidence](assurance.md) before assigning thresholds |
| R12 exceptions · all gates | No waiver for mandatory invariants. Hold medium-risk automatic waivers. Hold unresolved differences | Record authorized scope, reason, expiry and compensating checks for permitted exceptions only. Preserve SPEC change-brief process |
| R13 human acceptance · G1 | Policy 1.8.0 confirms a single feature gate. Leaf coverage evidence remains open | Verify authenticated binding of the accepted feature to every applicable leaf and its evidence. See [semantic review](semantic-review.md). Verify protected scope approval separately |

Each unresolved item blocks its affected claim. The [roadmap register](roadmap.json) leaves accountable_owner, disposition_revision and closure_decision unset for R02–R13. Before closing an item, record the accountable person, evidence revision and authorized decision. Reopen the affected scope when changed boundaries invalidate the evidence. Preserve earlier dispositions. Independent reconciliation must distinguish missing evidence from a genuine owner choice. Update this register with source revision, disposition, approving authority where required and impacted IDs before changing an obligation.

## R01 source intake and comparison

**Resolved for consolidation.** The owner selected the available GitHub documentation as the official reference for this work. The two Factory inputs at the time of that decision are [main audit](https://github.com/FabienMeyer/engineering-factory/tree/d92777d62fe6271062b61659dbc35a44f856d4e4/docs/audits) and [working documentation](https://github.com/FabienMeyer/engineering-factory/tree/f3aaa95b5ef6eda955ad40352d41abc2457f8a4c/docs). The audit appears in both trees and counts once. Preserve the pinned eLIMS obligations above within their original scope. Use the session register for the 221 approved directions, the audit for historical findings and the derived catalogue for proposed verification.

The archive and transcripts remain unavailable. Their absence no longer blocks G0. No verbatim fidelity, completeness against unseen clauses, independent sign-off, approval of derived checks or operational authority is inferred. Future revisions must identify changes against this reference. If original material later becomes available, compare the affected clauses and record discrepancies without silently replacing the reference.

### Supplementary reconstruction

The subsequently supplied working baseline package identifies itself as a condensed reconstruction. Its internal register and preliminary requirement mapping corroborate the GitHub snapshot at the level described in [verification](verification.md#supplementary-package-check). It is distinct from the original v0.3 ZIP and supplies no verbatim session record. Keep the GitHub source decision in force. See [candidate links](v03-audit-traceability.md#supplementary-session-mapping).

### Historical limitations and optional future comparison

The [audit](../audits/2026-12-17-factory-v0.3-audit.md) section 1 identifies engineering-factory-spec-v0.3.zip. If recovered, verify the digest above on the exact supplied bytes. A mismatch needs provenance investigation before relying on that copy. Match the member list by role below. Only two filenames are stated in the audit. Do not assume one archive member per session.

| Expected source role | Comparison target | Disposition today |
|---|---|---|
| README.md | Version, scope and source precedence | Original unavailable |
| AGENTS.md | Historical working instructions and authority limits | Original unavailable |
| Decision register | DEC-001 through DEC-014 and later S identifiers | Audit lineage only |
| Requirements | FR-001 through FR-018 and EF obligations | Direct proposed mappings only |
| Blueprint | Architecture boundaries, ownership and trust | Original unavailable |
| Roadmap | Milestones, dependencies and permitted parallel work | Original unavailable |
| Acceptance strategy | Evidence, thresholds, exceptions and release authority | Original unavailable |

Track session provenance separately for S1 through S7. For each original clause capture source revision, member or session, stable locator, obligation, scope, threshold, related IDs, disposition and reviewer. Distinguish retained, split, combined, stronger, conflicting and missing clauses. Preserve predecessor IDs and require explicit authority for supersession. Compare in both directions to detect catalogue additions without source support. Keep missing originals visible even if every graph edge resolves.

The archive digest can establish correspondence to the audited bytes. It cannot establish session completeness or publication rights. No archive storage or publication decision follows from this review.
