# Documentation verification — PR #2

## G0 documentary acceptance

The owner explicitly accepted the [reviewed documentation](https://github.com/FabienMeyer/engineering-factory/tree/998fa40f40616571ec850de7c2c14880759789fa/docs/baseline) following the favorable independent review. G0 is closed for revision `998fa40f40616571ec850de7c2c14880759789fa`. The [review record](https://github.com/FabienMeyer/engineering-factory/commit/c7311848e891f1929ebf21a9c0481f8d7224454e) documents the opinion and both resolved findings. This entry records the owner’s subsequent instruction in the working conversation. It does not represent a GitHub approval event.

The decision covers the documentary baseline only. It grants no waiver, operational qualification, product acceptance, merge, workflow activation, implementation or release authority. R02–R13 retain their scoped dispositions. Future substantive changes require separate assessment. The prior review below retains its original scope.

## Independent G0 review

**Favorable documentary opinion at [998fa40](https://github.com/FabienMeyer/engineering-factory/commit/998fa40f40616571ec850de7c2c14880759789fa).** The owner authorized a separate Codex agent, independent_g0, to review in read-only mode without the drafting conversation. This section records the returned opinion. It is an independent AI review, with no human acceptance, implementation mandate or operational qualification implied.

The reviewer examined [93940d5](https://github.com/FabienMeyer/engineering-factory/commit/93940d5eab944b7e15d1e6451861b451c96d41e7) against the pinned GitHub reference and returned a favorable opinion on all 30 control definitions in the [review inventory](continuation.md). Two follow-up findings were raised. The reviewer then inspected the [five-file correction](https://github.com/FabienMeyer/engineering-factory/compare/93940d5eab944b7e15d1e6451861b451c96d41e7...998fa40f40616571ec850de7c2c14880759789fa) and found both resolved for documentation. No remaining G0 blocker was identified. This record and subsequent status edits are outside the reviewed revision.

| Review area | Reviewer finding |
|---|---|
| Source and scope | R01 reflects the owner decision. The historical PR/QE and AC obligations, eight ADR decisions and distinct product claims remain identifiable. |
| Traceability | 221 decisions, 318 EF records, 1,346 graph keys and 2,418 reciprocal pairs. Every EF has an origin. |
| Evidence and exceptions | Independent evaluation, explicit missing coverage and separate Q6/Q7 authority are retained. No R12 exception was needed or granted. Parsing future verdicts remains unproven. |
| Planning | The 26 leaf dependency lists agree with the pinned plan, with no cycle. The 89 completion criteria are traceable. Priority grants no entry authority. G4 retains its independent route. |

| Finding | Reviewed resolution | Remaining evidence |
|---|---|---|
| S7-08 and R07 | PRD-003 line 128 and SPEC-003 line 157 limit deterministic post-session checks to 120 seconds per eLIMS chapter. The typical diff in SPEC line 295 adds an AC-27 measurement. Any confirmed overrun blocks G1. | Actual timing, reference diff and manifest evidence |
| S7-52 | The 12 R02–R13 records carry explicit owner, evidence revision and closure decision fields. Reopen an affected risk when a changed boundary invalidates the evidence. | These fields are unassigned. Complete them before closing each item. |

The reviewer compared pinned documents and the correction. The review did not re-inspect live issues, executable policies or effective GitHub controls. No product check was counted as passed. R02–R13 retain their scoped dispositions. G1 and #142 remain outside this authorization.

## Supplementary package check

The working reconstruction has ten entries, including a manifest. All nine listed payloads matched their declared SHA-256 digests. This confirms internal consistency only. The package digest differs from the v0.3 digest reported in the audit. No private archive, original file payload or transcript was added to the repository.

Compared with the early GitHub snapshot 25dcc2c, six Markdown documents match after trimming outer whitespace. The repository README adds a publication note. All 221 distinct decision IDs and summaries match the GitHub register. The 18 FR records agree on decision lineage and historical status category, including the two absent targets. The source supplies candidate sessions, not fine-grained approval of individual links.

Three proposed session links bring the graph to 2,418 reciprocal pairs. All 33 candidate session associations can now be followed directly from FR to session decision or through a directly mapped EF record. The 90 direct FR-to-EF links remain unchanged. The earlier sections below describe historical checkpoints.

## Consolidated check at 56a5ea6

The following counts describe the current catalogue. Sections below preserve earlier checkpoints and their historical counts.

| Area | Result |
|---|---|
| PR scope | 26 files under docs/baseline, including eight readable JSON documents |
| Decision register | 221 seed summaries match their decision text. Each seed links to its decision and the decision to its first normalized record |
| Catalogue | 318 distinct EF IDs, 318 distinct V IDs, one primary Q category per check and one first-review milestone per requirement |
| Graph | 1,346 keys and 2,415 reciprocal pairs. No empty or duplicate neighbor lists, missing reverse links or unresolved requirement references detected |
| Historical sources | Compared the 21 PR/QE records and 35 AC scenarios again with the pinned fields listed below. All 89 completion texts and 224 evidence entries occur in their respective plan sections |
| Delivery | 26 leaves in dependency order. Each of 37 AC/OC records has one primary leaf. Supporting references agree in both directions |
| Roadmap | G0–G7 predecessor order, allocations and all 13 reconciliation mappings agree. Product profiles, expansion routes and benchmark control references resolve |
| Scope review | Added 21 links across R03, R04, R05, R06 and R10. Refined ten existing checks without changing requirement IDs. The candidate source and tests were inspected only |

Relative Markdown destinations and section references were checked within the baseline, with the root license and historical audit as repository references. This review does not establish an independent semantic verdict, operational containment, execution readiness or original-source completeness.

## Original catalogue snapshot

Input 25dcc2c. Leaf matrix 4ad9005. Catalogue and graph 6fe9b4e. Scope limited to docs/baseline on the PR branch. Checks below concern documentation only. No product tests, workflow runs, merge or deployment requested.

| Check | Observed result |
|---|---|
| Read back committed JSON from GitHub and compare with assembled records | Catalogue, graph and leaf matrix matched |
| Compare PRD ID, obligation and priority/threshold and SPEC AC ID, parent, Given, When and outcome against pinned tables | 21 PR/QE rows and 35 AC rows matched in order |
| Resolve all PRD and SPEC EF references and all seed/decision pairs | 221 seeds mapped. All referenced EF IDs resolve |
| Check distinct EF and V keys, nonempty requirement and check text, source, milestone and criterion links | 306 requirements and 306 planned checks. All unassessed |
| Traverse every neighbor and require the reverse edge | 1,212 keys, 1,584 unique undirected links, no missing reverse |
| Compare published eLIMS Dependencies fields with pinned plan | 26 of 26 matched. Every predecessor appears earlier in plan order. Two roots, serialized #142 first |
| Check one primary leaf and an evidence mapping per AC/OC | 35 AC and 2 OC covered. AC-34 still requires a real session |
| Compare governance increment requirement text by ID | 19 of 19 preserved |

To repeat, parse JSON as UTF-8, index records by exact ID and reject duplicate keys. For each record look up its milestone, decisions, historical sources and criterion in the graph and verify reciprocal membership. For each AC join the SPEC table to the plan by AC ID, expand inclusive evidence ranges and retain both minimum and artifact requirements. Compare issue dependencies using ISSUE numbers, keeping GitHub numbers separately. Revalidate after changes.

Structural coverage cannot establish semantic completeness, source approval, live containment or independent qualification. The audit mapping is secondary. [R01–R13](reconciliation.md) identify remaining evidence and decisions.

## Leaf completion cross-check

Correction to the snapshot count above — the original total of 991 omitted the 221 EF-DER seed keys. The committed graph at 6fe9b4e contained 1,212 keys and 1,584 reciprocal pairs.

For all 26 published leaves, compare each completion checkbox with its own ISSUE section in the pinned plan. All 89 texts match. Check the published number against the plan's issue table and resolve each proposed EF reference. The expanded graph has 1,301 keys and 1,852 reciprocal pairs including checklist links and ticket PR/QE references. A checklist item can add a constraint beyond the summary of its linked requirement.

## Semantic pass

Compared all 26 Human gate fields to the feature-mode plan and retained the PRD/SPEC scope question as R13. Refined 17 existing records without renumbering. The [review](semantic-review.md) records eight overlap groups, five SPEC decisions, eight execution profiles and the outstanding assumption checks. No product verdict or independent sign-off follows.

## Evidence contracts and feature acceptance

Static inspection of policy 1.8.0 resolves R13 gate placement. The critical package retains one human gate at the feature PR. Exact revision coverage remains unassessed. See [policy findings](semantic-review.md).

Re-read the published bodies of eLIMS #142–167. Compare each Evidence contract bullet in order with the matching ISSUE section in pinned ISSUE-PLAN-003, trimming list markers and outer whitespace. All 224 entries across 26 contracts matched. These entries include exclusions and shared obligations. They are not 224 independent tests.

For each of 35 ACs, compare SPEC minimum category names with the primary leaf's contract, including embedded category labels under leaf-specific evidence. Handle human acceptance once at feature level. Two primary contracts lack an explicit label for a minimum category. This is a text comparison. An absent label does not prove missing evidence and a matching label does not establish sufficiency.

| Criterion | Finding | Review disposition |
|---|---|---|
| AC-3 · ISSUE-302 · #143 | The test PR is labeled operational. SPEC additionally requires system validation. | Retain both. Require a system record demonstrating trusted base execution and a workflow log from the test leaf. Reuse one run only if both boundaries and the exact candidate are demonstrated. |
| AC-26 · ISSUE-325 · #166 | Documentation checks and cited PR data are explicit. SPEC requires regression tests for all ACs. | Retain regression evidence at package level linked to the assessed revision alongside the cost and quality review. A documentation build alone cannot satisfy regression coverage. |

Additional checks against the plan summary:

- ISSUE-314 requires system validation of a forced failure despite omission from the summary's system list. Preserve AC-16 focused and system evidence.
- ISSUE-307 requires operational validation of the automation identity despite omission from the summary's operational list.
- The summary calls for the plugin suite on every leaf. ISSUE-325 and ISSUE-326 list documentation checks without a regression entry. Retain the plan obligation and record per-leaf results. Package evidence cannot silently waive a leaf obligation.
- AC-2 needs the mapped system and security artifact as well as the operational minimum. No checklist or summary replaces the full SPEC evidence contract.

## Direct audit coverage at 73934d6

The [audit crosswalk](v03-audit-traceability.md) adds 90 direct FR-to-EF associations over the 18 section 3 targets. Twelve new proposed controls bring the catalogue to 318 EF records and 318 V identifiers. The graph now has 1,325 keys and 1,990 reciprocal pairs. Earlier counts describe prior snapshots.

Read back the catalogue, graph and crosswalk from GitHub. All three matched the assembled files. Checked unique EF and V IDs, each record's milestone, decision, source and verification neighbors, reverse membership of every edge and equality of the Markdown FR lists with graph EF neighbors and catalogue source memberships. Scope is audit-derived. Original archive fidelity and independent qualification remain open.

For #142 compared the published exclusive resource list to pinned delivery, planning, feature, manifest and check writers and all three workflow upload selectors. [Review record](redaction-review.md) separates listed paths, uncovered writers and owner-local selection. No outputs were generated or uploaded.

## Roadmap review at f7879b0

All 318 EF records resolve to one first-review milestone. The eight allocation lists agree with the EF neighbors of G0–G7. All 13 reconciliation rows match their direct milestone assignments in the [structured roadmap](roadmap.json). R12 applies at all eight. The graph gained 78 reciprocal pairs for review items, giving 1,338 keys and 2,068 pairs. The 90 direct audit links remain intact.

Checked that each predecessor appeared earlier in the review order, every route referenced existing controls and every G7 allocation occurred in at least one route. All six routes were inspected separately from milestone dependencies. EF-NORM-S5-13-01 now carries SDK / knowledge scope, consistent with the lexical baseline and optional hybrid extension. Its G7 allocation and ID are unchanged.

Four in-memory negative controls triggered the intended checks. Adding G6 as a predecessor of G0 failed ordering. Increasing the G4 count failed allocation comparison. Adding G4 to R04 failed register comparison. Removing the hybrid route left a G7 allocation uncovered. No altered fixture was committed. These checks exercise document consistency only.

## Qualification allocation at e961661

The eight Q categories add 318 reciprocal pairs, bringing the graph to 1,346 keys and 2,386 pairs. Read back the graph, profile definitions and assurance guide from GitHub. The files matched the assembled records. Verified that every catalogue check appears under exactly one primary Q identifier, that each category count matches its list, that all reverse edges exist and that each of the six profile focus lists and milestone references resolves.

Three in-memory alterations were rejected independently. Copying an activation check into release created duplicate membership. Removing a Q4 backlink broke reciprocity. Dropping a Q3 member changed the expected count. These checks verify structure only. Independent review of applicability and evidence quality remains outstanding.

## Measurement review at 213ab3e

Recomputed all 20 synthetic examples in [benchmark.json](benchmark.json) after reading the committed file from GitHub. Each of 12 measures has an example. Compared finite results within 10⁻¹² for arithmetic verification and matched null exactly for empty populations. That tolerance does not change any acceptance threshold. Seven measures carry proposed targets and five request reporting only. All 19 distinct EF references resolve to catalogue checks with one primary Q category.

The arithmetic includes boundary and below-target values, negative character accuracy from excess insertions, unequal query populations, stale versus supported citations and zero accepted outcomes. This verifies example calculations only. No SDK extraction, retrieval, model call or live assessment was performed.

## Recovery review at 65bcfcd

Compared the catalogue against 4d3481b. Thirteen check descriptions changed. All 318 records retained their other fields, including source links, scope, requirement text and identifiers. Checked reciprocal requirement links to source, decision, milestone and criterion nodes. Compared AC-17, AC-18 and AC-33 dispositions with the ISSUE-315 and ISSUE-316 checklist entries.

Recomputed the six synthetic time examples in [assurance](assurance.md#recovery-evidence-and-measurement). They cover positive intervals, zero intervals, missing recovery point, missing return to service and both invalid orderings. These calculations do not measure an actual outage or establish an RPO or RTO. No restore or provider action was performed.

## Configuration and budget review at be8ee8d

Compared the 318 catalogue records with c7b1ede. Nine check descriptions changed and all other fields matched. R09 now references 12 controls and G3. Its eight additional links bring the graph to 2,394 reciprocal pairs across 1,346 keys. Checked every adjacency list for duplicate and missing reverse links. Compared all 13 roadmap review items with graph control and milestone neighbors.

Recalculated the six synthetic [budget examples](architecture.md#configuration-and-admission-review) from the shared and project balances. Three requests fit both balances and three exceed at least one. This checks arithmetic only. No scheduler, isolation backend or provider was exercised. Neither configuration precedence nor cross-installation authority is inferred from the examples.

## R01 repository inventory

Compared the complete recursive Git trees for main at d92777d62fe6271062b61659dbc35a44f856d4e4 and the working branch at f0d366d2d490f79060c1b58fcebd629b45eecfe0. Neither listing was truncated. All four main files have identical Git blob IDs on both revisions. The working tree adds only 26 files under docs/baseline.

- [main audit directory](https://github.com/FabienMeyer/engineering-factory/tree/d92777d62fe6271062b61659dbc35a44f856d4e4/docs/audits) contains one Markdown audit, blob 079a3000c21be671980528fb92bb4d6f55f09a3d. Its specification input row identifies the archive and digest.
- [Working documentation](https://github.com/FabienMeyer/engineering-factory/tree/f0d366d2d490f79060c1b58fcebd629b45eecfe0/docs) contains audits, baseline and prompts. The prompt is a continuation guide. The decision register identifies its entries as condensed reconstructions.
- The GitHub releases listing returned no releases. Neither examined tree contains the ZIP, its seven original members as a set or the seven session transcripts.

Use the audit and baseline as available secondary sources. The matching audit blob provides one source across both trees. It does not independently corroborate itself. This inventory is limited to the named revisions and release listing.

## Allocation and owner criteria review

The [reviewed input](https://github.com/FabienMeyer/engineering-factory/tree/aa087ba8b59418c028a5d022caf199d1a1441228/docs/baseline) contains 318 distinct EF identifiers and 318 distinct verification identifiers. All 221 decision keys occur in the catalogue. The 375 decision references and 203 source references resolve in both directions in the [index](traceability.json).

To reproduce the [allocation table](roadmap.md#first-review-by-evidence-category), group [records](requirements.json) by milestone. Follow each criterion to its two neighbors, the originating requirement and one primary Q category. Check the reverse links. Compare each G node's EF set with that group, its R set with review_items and both with the published roadmap row. All eight rows matched the [structured roadmap](roadmap.json). These counts describe coverage of planned checks. They do not report test outcomes.

### Owner criteria outside SPEC-003

The [approved issue plan](https://github.com/FabienMeyer/elims/blob/a67c8f0f7baaf59d3020611f4f87fc9ad1568251/docs/product/issues/approved/ISSUE-PLAN-003-software-factory-v2.md) text matched the historical copy at `77522f62c591793031af76857e43702f616854c5`. Both owner rules and their primary and supporting assignments matched the [leaf matrix](elims-qualification.json). Together with the [35 SPEC criteria](spec-003-traceability.md#source-comparison-at-the-g1-reference), these account for 37 criterion records.

| Owner rule | Primary checks on #143 | Supporting evidence on #145 and #146 |
| --- | --- | --- |
| OC-1 · EF-SEC-008 / V-SEC-008 | CC-302-01 and CC-302-05 cover trusted checkout and exclusion of candidate execution. Reject either violation independently. | CC-304-03 covers delivery. CC-305-03 covers planning and feature. Verify each job before retiring its exception. |
| OC-2 · EF-SEC-009 / V-SEC-009 | CC-302-02 and CC-302-05 cover explicit cache disablement and absence of cache steps in credential-bearing jobs. Test both conditions separately. | Read CC-304-03 with CC-304-04 for trusted delivery, including exclusion of session-writable cache restores. CC-305-03 extends the rule to both other workflows. |
| OC-2 · EF-SEC-010 / V-SEC-010 | CC-302-02 prohibits session cache saves. Retain a failing save fixture and a compliant control. | Follow EF-SEC-010 to CC-304-04 even though its text omits the OC identifier. CC-305-03 covers planning and feature. |

The plan starts with six workflows under lint (elims-status, elims-merge, elims-learn, elims-report, elims-main-guard and elims-label-waves). CC-302-05 limits pending exceptions to delivery, planning and feature. The planned count falls from three to two after delivery and to zero after planning and feature. Require the lint report and configuration review for each transition. Disabled workflows supply no evidence that an exception was resolved. No transition is claimed here.
