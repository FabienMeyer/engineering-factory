# Continuation guide

Resume on docs/consolidated-architecture-baseline in draft PR #2. The mandate covers documentation on this branch only. Keep main untouched. No merge, workflow activation, implementation, repository creation, credential changes or product release.

## Current handoff

[eLIMS integration and January checks](migration.md#elims-integration-and-january-checks) records the authorized merges for #158–160. Use `b9a466b` to inspect their combined state. Do not reapply the local patches. All real platform checks remain deferred until the owner returns in January.

Keep the historical eLIMS source at `77522f6` in [roadmap.json](roadmap.json). For ISSUE-301 qualification use the [owner-selected commit](g1-reference-review.md#qualification-revision-for-issue-301) `a67c8f0f7baaf59d3020611f4f87fc9ad1568251`. The owner has already decided both scopes. Do not substitute a moving branch tip.

| Topic | Evidence already recorded | What remains |
| --- | --- | --- |
| ISSUE-301 | The patch merged in eLIMS PR #170. The owner approved the [72-case offline report](g1-reference-review.md#owner-review-of-the-offline-report). | Keep #142 open pending the applicable evidence contract. Avoid duplicate implementation. |
| R08 | The [24 supplementary simulations](g1-reference-review.md#supplementary-offline-checks-for-r08) found that a marker survives interruption after finalization. | Keep Actions disabled. Hosted cancellation remains deferred. Check actual artifact availability if authorized evidence arrives. Retain the separate [cache and checkout controls](verification.md#owner-criteria-outside-spec-003). |
| R13 | [Owner approval](g1-reference-review.md#r13-owner-approval-and-github-evidence) is recorded. | Verify the authenticated feature receipt against the final candidate and leaf evidence. Keep protected scope approval separate. No additional conversational vote is needed for the recorded decision. |

For new evidence, identify the affected requirement, check, revision and scope before updating a disposition. Review [all G1 items](reconciliation.md) including R04–R07 and R12. The two highlighted items above do not exhaust G1. Consult the [cross-milestone links](roadmap.md#controls-reviewed-at-other-milestones) before carrying evidence between reviews. Earlier offline permissions covered the recorded runs only.

## Independent G0 review

R01 is resolved under the [GitHub reference decision](reconciliation.md#r01-source-intake-and-comparison). Do not wait for the original archive or verbatim session records. The supplied [working reconstruction](verification.md#supplementary-package-check) was compared separately. If new evidence appears, review its provenance and affected obligations without silently changing the reference.

The [independent review record](verification.md#independent-g0-review) covers 93940d5 and the corrections at 998fa40. Both documentary findings are resolved. The owner [accepted G0](verification.md#g0-documentary-acceptance) at 998fa40. G1 remains open. Preserve the exact reviewed revision and assess later substantive changes separately. The author’s structural checks do not supply an independent verdict. For future reassessment use all 30 records allocated to G0 in [requirements](requirements.json) using these groups. Ranges include both endpoints.

| Decisions | Review question | Evidence |
|---|---|---|
| S7-01–03, S7-07–09, S7-57 | Does each retained source obligation have a disposition, product scope and check? Can a stronger source constraint be lost in normalization? | [Source register](reconciliation.md), [audit crosswalk](v03-audit-traceability.md), PRD, SPEC and ADR mappings |
| S2-13, S7-05, S7-56, S7-58–59, S7-71–72, S7-75 | Do links work in both directions, preserve evidence independence and distinguish missing, invalid and failed observations? Can an exception bypass an invariant? | [Graph](traceability.json), [assurance](assurance.md), [semantic review](semantic-review.md) and R12 |
| S5-26, S6-45, S7-36, S7-38–40, S7-45–47, S7-49, S7-53, S7-55 | Can each track identify its entry authority, prerequisites, ownership, capacity assumptions and stopping conditions? | [Roadmap](roadmap.json), [migration](migration.md), [leaf matrix](elims-qualification.json) |
| S7-10, S7-51–52 | Are planned observations distinct from demonstrated outcomes? Are unresolved risks visible at the affected claim? | [Verification](verification.md), [qualification](qualification.json) and R02–R13 |

For every finding record the source locator, affected IDs, expected correction and blocking scope. Confirm that G0 exceptions do not weaken mandatory controls. Keep unresolved product decisions attached to the affected milestones. Recheck any changed scope before closure. Keep documentary acceptance separate from implementation authority.

