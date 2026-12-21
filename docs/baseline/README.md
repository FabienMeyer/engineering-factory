# Engineering Factory — consolidation baseline

The owner approved the 221 architectural directions and designated the pinned GitHub documentation as the official consolidation reference. The owner [accepted the G0 documentary baseline](verification.md#g0-documentary-acceptance) at 998fa40 following independent review. Product checks remain unassessed. G1–G7 remain open.

## Post-G0 reference update

The [eLIMS evidence review](g1-reference-review.md) records an existing merge for #142 on eLIMS main. The owner selected `a67c8f0` for #142 qualification. The [eLIMS integration and January checks](migration.md#elims-integration-and-january-checks) cover the separate #158–160 changes merged through `b9a466b`. The [dependency review](roadmap.md#g1-dependency-and-acceptance-review) maps the 22 successors of #142 and the separate #158 path. Hosted cancellation evidence and the authenticated feature receipt remain outstanding. This update preserves the accepted G0 revision.

## Current review status

The catalogue contains 318 proposed requirements and 318 planned checks. [Verification](verification.md) separates the current cross-check from earlier snapshots. [R01](reconciliation.md#r01-source-intake-and-comparison) records the source decision and historical gaps. The [independent review](verification.md#independent-g0-review) was favorable at 998fa40 after both documentary findings were addressed. The original ZIP and transcripts are optional future evidence.

The [G2 candidate record](migration.md#g2-candidate-record) documents the parser, callers, test limitations and license evidence. [Essential review boundaries](roadmap.md#essential-review-boundaries) distinguish observation, operator authority and the two-consumer release gate. Both are review inputs only.

## Reading paths

- Start with [architecture](architecture.md) and [decisions](decisions.md). The register is a condensed reconstruction. [Inventory](decision-obligation-index.md) and [seeds](decision-obligation-index.json) preserve the original assignments. The [additional requirements table](decision-obligation-index.md#additional-requirements-by-decision) lists the 68 decisions that also link to shared or historical controls.
- Use [requirements](requirements.json) for the current catalogue and [traceability](traceability.json) for lookups in either direction. Read [reconciliation](reconciliation.md) before resolving differences.
- Historical views cover [audit](v03-audit-traceability.md), [PRD](prd-003-traceability.md), [SPEC](spec-003-traceability.md) and [ADR](adr-003-reconciliation.md). The [leaf matrix](elims-qualification.json) adds owner criteria, primary and supporting work, dependencies and evidence.
- Review [assurance](assurance.md), [migration](migration.md), [roadmap](roadmap.md), [checks](verification.md) and [continuation](continuation.md).

## Identifier rules

Keep Sx-nn for decisions and EF-DER-Sx-nn for inventory only. EF-NORM-Sx-nn-01 is the first derived requirement for that decision. Preserve existing EF-domain-number identifiers for cross-cutting or historical controls. Both forms are stable keys in the same catalogue. Never count overlapping controls as independent evidence. V- replaces EF- to name the proposed check. Subsequent splits receive fresh IDs with explicit predecessor links. Never recycle retired IDs.

The [first increment](requirements-increment-01.md) and [governance increment](requirements-increment-02-governance.md) with its [JSON](requirements-increment-02-governance.json) are provenance snapshots. Their next-step notes describe that increment only. All 27 IDs remain resolvable. EF-SEC-001 and EF-GOV-001 retain their initial scope plus the eLIMS scenario. EF-NORM-S3-07-01 overlaps EF-SEC-001, EF-NORM-S3-12-01 overlaps EF-ASR-001 and EF-NORM-S3-17-01 overlaps EF-REC-001. Use the broader EF-domain control when reporting shared coverage and retain the session check for source review. S4-21 and S6-05 test the same Doctor invariant at runtime and installation boundaries.

## Reading the graph

Look up a key in index. Each neighbor links back. DEC → FR → session denotes audit lineage. FR → AC is relevant historical context only. ADR-003.n names numbered ADR decisions. PR/QE → AC is the SPEC assignment. Source → EF → V is proposed coverage. G → EF is the first planned review, including future capabilities whose plans are reviewed early. AC/OC → ISSUE → elims# links work, with roles in the leaf matrix. Leaf dependencies are directed in depends_on. Milestone reviews use prior_reviews in the [structured roadmap](roadmap.json). Filter G neighbors by EF- for allocations and by R followed by two digits for reconciliation items. R → EF identifies controls relevant to closure. It does not move their first review. Join by exact key, never by numeric suffix alone.

Example — AC-27 links QE-8, EF-ASR-004 and ISSUE-308. From elims#149 follow ISSUE-308 back to AC-27, then EF-ASR-004 to S4-18, S7-20 and V-ASR-004. Require manifest timing for a typical diff. A matching link does not establish a pass.

## Leaf completion checks

Use CC-301-01 through the per-leaf entries in [the matrix](elims-qualification.json). The middle number identifies the pinned ISSUE, the last identifies its original checkbox position. Keep IDs stable on reorder. Each CC links to the ISSUE, relevant EF records and any explicitly mentioned AC/OC. The ticket's product_sources are direct PR/QE references. For example, ISSUE-303 has no primary AC but CC-303-02 still prohibits the publication module importing the session module. Apply the entire checklist even where criteria is empty.

See the [semantic review](semantic-review.md) for overlapping controls, profile scopes and unresolved acceptance granularity.

## Evidence review

Read evidence_contract on each leaf alongside the SPEC minimum and artifact tuples on each criterion. The feature_gate applies once to the complete feature. The field minimum_without_primary_label identifies SPEC categories to check beyond explicit primary ticket labels. See [verification](verification.md) for interpretation and [R13](semantic-review.md) for the policy basis.

## Audit coverage and first reference increment

[Direct FR coverage](v03-audit-traceability.md) maps each audit target to proposed EF controls. The requirements source list and graph carry the same FR keys. [Output coverage](redaction-review.md) records the #142 inspection points, ownership gaps and offline acceptance cases. R08 remains open.

## Qualification by product

Start with [assurance](assurance.md) and the [six review profiles](qualification.json). In the graph, follow EF → V → Q for the primary evidence category. For the reverse lookup, follow Q → V → EF. Filter V neighbors by prefix when resolving a check to its requirement. G records indicate milestone review. Q records classify evidence. Neither records a result.

## SDK and AI measurements

Use [benchmark definitions](benchmark.json) with the [measurement and AI profile guide](assurance.md). Each metric references existing EF records. Follow their V and Q links in the graph. Metric names are local to the benchmark file. The examples contain synthetic counts only.

For interrupted operations and restore drills, see [recovery evidence and measurement](assurance.md#recovery-evidence-and-measurement). R11 remains open for service-specific objectives.
