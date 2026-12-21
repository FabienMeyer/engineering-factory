# Continuation guide

Resume on docs/consolidated-architecture-baseline in draft PR #2. The mandate covers documentation on this branch only. Keep main untouched. No merge, workflow activation, implementation, repository creation, credential changes or product release.

## Independent G0 review

R01 is resolved under the [GitHub reference decision](reconciliation.md#r01-source-intake-and-comparison). Do not wait for the original archive or verbatim session records. The supplied [working reconstruction](verification.md#supplementary-package-check) was compared separately. If new evidence appears, review its provenance and affected obligations without silently changing the reference.

The [independent review record](verification.md#independent-g0-review) covers 93940d5 and the corrections at 998fa40. Both documentary findings are resolved. The owner [accepted G0](verification.md#g0-documentary-acceptance) at 998fa40. G1 remains unauthorized. Preserve the exact reviewed revision and assess later substantive changes separately. The author’s structural checks do not supply an independent verdict. For future reassessment use all 30 records allocated to G0 in [requirements](requirements.json) using these groups. Ranges include both endpoints.

| Decisions | Review question | Evidence |
|---|---|---|
| S7-01–03, S7-07–09, S7-57 | Does each retained source obligation have a disposition, product scope and check? Can a stronger source constraint be lost in normalization? | [Source register](reconciliation.md), [audit crosswalk](v03-audit-traceability.md), PRD, SPEC and ADR mappings |
| S2-13, S7-05, S7-56, S7-58–59, S7-71–72, S7-75 | Do links work in both directions, preserve evidence independence and distinguish missing, invalid and failed observations? Can an exception bypass an invariant? | [Graph](traceability.json), [assurance](assurance.md), [semantic review](semantic-review.md) and R12 |
| S5-26, S6-45, S7-36, S7-38–40, S7-45–47, S7-49, S7-53, S7-55 | Can each track identify its entry authority, prerequisites, ownership, capacity assumptions and stopping conditions? | [Roadmap](roadmap.json), [migration](migration.md), [leaf matrix](elims-qualification.json) |
| S7-10, S7-51–52 | Are planned observations distinct from demonstrated outcomes? Are unresolved risks visible at the affected claim? | [Verification](verification.md), [qualification](qualification.json) and R02–R13 |

For every finding record the source locator, affected IDs, expected correction and blocking scope. Confirm that G0 exceptions do not weaken mandatory controls. Keep unresolved product decisions attached to the affected milestones. Recheck any changed scope before closure. Keep documentary acceptance separate from implementation authority. Read the [eLIMS reference update](g1-reference-review.md) first. The #142 patch has already been merged into eLIMS main. Preserve that evidence, verify the intended integration reference and obtain bounded authority before any execution. Do not reimplement the leaf from its open ticket state.
