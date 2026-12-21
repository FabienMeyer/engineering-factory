# Reference architecture
Python modular monolith initially; actual isolation for execution, assurance and publication. CLI and responsive local Control Center use shared typed command/query services, never direct state writes. Trusted coordinator owns policy, lifecycle, registry, scheduling, resources, recovery and journal. Candidate worker produces bounded artifacts; independent base-pinned evaluator verifies exact candidate; trusted publisher revalidates authority, evidence, target and confidentiality, records intent, performs conditional operation and reconciles receipt. No privileged publication credentials in worker. Worktrees are not sandboxes.

Lifecycle: Understand, Plan, Design, Realize, Verify, Validate, Deliver, Learn. Adapt only within policy; preserve eLIMS mandatory chapters and sequential chapter 6. Objective → feature → leaf → activity → attempt → operation. Roles distinct from agents; skills versioned with inputs, outputs, dependencies, tools, evidence and permissions. Autonomy A0 advisory through A4 bounded standing delegation; never unrestricted. Risk derived independently; deny overrides permit, missing mandatory evidence holds. Approvals bind authenticated actor, role, event, action, project, target digest, scope, policy and expiry.

Runtime: SQLite preferred, single transactional writer and append-oriented redacted journal; protected content-addressed artifacts, Git normative source, indexes and board projections derived. Leases with generation fencing; expiry alone does not prove termination. Stable operation IDs, reconcile uncertain effects before retry. Global sequential premium admission within authorized coordination scope; local execution only qualified; no silent paid fallback. Budget reservations and restrictive hierarchical ceilings. Passive metrics, human-only initiation of improvements.

AI: E0 deterministic, E1 local, E2 economical hosted, E3 premium, E4 human; choose least-resource suitable qualified profile, not a fixed ladder. Context compiler layers governing instructions, activity, objective, retrieved knowledge, working context and reserve. No silent truncation; decompose or hold. Retrieved data untrusted. Measure total resources per comparable accepted outcome.

Document SDK independent of Factory: hash source revisions, native parse and selective OCR, canonical structured representation with page/section/table/figure anchors, cache extraction by parser/config digest, lexical FTS5 initial, optional hybrid retrieval, structural expansion and explicit coverage. Cache layers source/extraction/representation/embedding/retrieval/analysis/provider; authorize before lookup; project isolation. Research Assistant independent GUI, French/English, collect screen extract appraise compare synthesize export; distinguish source facts, interpretation and clinical judgment. Zotero read-only candidate. SDK does not own scientific appraisal or Factory governance.

Products: Essential governed engineering loop; Complete expanded capabilities; SDK standalone API/CLI; research app standalone; eLIMS reference consumer. Factory and eLIMS existing repositories; document-intelligence and research-assistant proposed only. Capability owns contracts, single implementation owner, immutable consumer pins, independent versions and releases. No shared contracts repo initially. License review before extraction/distribution. CLI-first GUI minimum remains unresolved. Install discover/compose/plan/authorize/install/configure/qualify/activate; Doctor read-only. Backup classified consistent state, restore isolated then reconcile and authorize. Remote access optional and separately qualified.

## Configuration and admission review

The [historical audit](../audits/2026-12-17-factory-v0.3-audit.md) sections 3, 7 and 10 and decisions S1-06, S3-05, S4-06, S5-08 and S6-06 constrain the following proposed checks. [R02 and R09](reconciliation.md) remain open.

### R02 — effective settings

For a decision, retain the setting name, applicable layer, source revision, declared type and unit, authority, effective result and reason. Record redacted references for sensitive inputs. Distinguish binding restrictions from preferences. The inventory of mandatory, default, organization, project, profile and activity inputs does not establish their override order.

| Input pair or change | Expected review result |
|---|---|
| A mandatory restriction forbids an action and an activity requests it | Deny the action regardless of discovery order. Name the binding restriction. |
| Organization and project each restrict allowed destinations | Only their intersection remains eligible. An empty intersection permits no destination. |
| A project explicitly sets a zero spending ceiling and a profile requests paid work | Preserve zero. An absent value has no such meaning without a declared default. |
| A project and profile specify incompatible ordinary preferences without an approved resolution rule | Hold the affected operation and report both revisions. File order cannot supply authority. |
| Multiple layers specify the same permitted value | Preserve each contributing source. Agreement cannot by itself grant access. |
| Authorization changes after preparation | Revalidate current restrictions before dispatch. Keep the original snapshot for audit. |

To close R02, identify which keys are overridable, the applicable authority and precedence for each conflicting class, and the meaning of missing, explicitly cleared and invalid values. Check approved examples in both discovery orders. Preserve mandatory denials even if a preferred value changes.

### R09 — shared premium execution

Admission requires applicable authority, qualified suitability, budget capacity and an available execution slot. Evaluate each independently. A budget reservation cannot grant a paid fallback. A human request for improvement cannot authorize spending by itself. Passive collection must not initiate experiments.

For the proposed checks below use one accounting unit and one period. At each applicable level, available capacity equals ceiling minus settled usage minus outstanding reservations. The shared ledger already includes descendant usage. Do not subtract project debits from the shared balance a second time. Compare the same request to each balance separately. Never pool different currencies, time windows or resource types.

| Case | Shared ceiling / spent / reserved | Project ceiling / spent / reserved | Requested | Budget only |
|---|---|---|---:|---|
| 1 | 10 / 5 / 2 | 8 / 2 / 1 | 3 | Fits |
| 2 | 10 / 5 / 2 | 8 / 2 / 1 | 4 | Exceeds |
| 3 | 20 / 5 / 2 | 8 / 5 / 2 | 2 | Exceeds |
| 4 | 20 / 5 / 2 | 8 / 5 / 2 | 1 | Fits |
| 5 | 10 / 6 / 0 | 8 / 0 / 0 | 3 | Fits |
| 6 | 10 / 6 / 3 | 8 / 0 / 0 | 3 | Exceeds |

Cases 5 and 6 illustrate two projects competing for four remaining shared units. Each requests three. After the first reservation only one unit remains shared. The second project cannot reserve three even with an unused local budget. Reverse arrival order and verify that at most one reservation succeeds. This example sets no scheduling priority. For a confirmed cancellation before dispatch release the reservation once. For an uncertain remote effect reconcile actual usage before treating the reservation as free. Record any overrun explicitly.

For execution, record the authorized coordination scope, projects, installations, operation IDs, generation, admission, actual start and confirmed end on comparable clocks. Compare execution intervals, including across installations inside that scope. Adjacent intervals may share an endpoint. An unknown end or ambiguous clock ordering cannot prove serialization. On suspension, retain affected admission holds and reconcile outstanding effects. Fencing a stale writer alone cannot prove a remote premium call stopped.

R09 requires evidence of the declared scope, contention, suspension, reservation settlement and absence of unapproved paid calls. A project-local limit or eLIMS Chapter 6 ordering cannot demonstrate shared exclusion. G3 reviews the control. G5 needs the two real consumers on the same pin. Neither milestone defines the cross-installation authority boundary.
