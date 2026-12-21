# Migration and delivery
Track A: preserve existing eLIMS leaves #142–167 and actual dependencies; one leaf at a time. #142 first, synthetic credentials only, failing tests first. Expand ownership or serialized owner-local companion to cover all three runners, run_check, manifests, streams, comments, receipts and workflow upload paths including always() steps. Independent scan blocks rejected outputs even on cancellation. #143 trusted code/workflow lint and #144 decomposition precede #145 delivery split; #146 planning/feature split; #147 authenticated gates after #144; #148 identity after #145–147. #149–152 policy; #158–160 definitions (158 independent root after first leaf); #153–157 recovery; #161–167 metrics/rollback. Verify actual graph before scheduling. Keep workflows suspended until separately qualified and authorized. No credential-bearing candidate jobs, privileged caches or session cache saves. GitHub App preferred, qualified bot fallback; effective branch protection requires owner authorization.

Track B: contracts and narrow vertical slices. After applicable trust/recovery gates, inspect session_stream.authored_strings as first extraction candidate. Ledger: component ID, source path/SHA, owner, contract version, consumers, tests, attribution, rollback pin; stage, qualify, accept transfer, remove duplicate implementation at cutover. Keep eLIMS product data/config/docs local. Independent fixtures for assistant/subagent/tool-result/unknown/malformed. Same pin in two distinct real consumers, no core edits, project isolation and shared premium contention test. Essential candidate may precede formal two-consumer release.

Track C: independently authorized SDK MVP native PDF, hash, anchors, persistent cache, lexical retrieval, Python API/CLI, isolation and French/English tests; OCR/layout if representative needs require. Hybrid retrieval later if measured value. Track D: research user discovery and MVP, local Control Center, second Factory consumer and Complete expansion. SDK use alone does not qualify second Factory consumer. No calendar promises; eligibility before priority, capacity and premium constraints apply.

Milestones G0 reconciled baseline; G1 secure reference; G2 first extraction; G3 Essential candidate; G4 SDK; G5 independent consumer; G6 Essential release; G7 expansion. Dependency network, not strict sequence. All implementation and external effects separately authorized.

## Track A scheduling record

**Observed after the baseline review.** The [merged #142 change](g1-reference-review.md) is present on eLIMS main and absent from the observed #141 integration tip. Review existing evidence before any new work. Keep the graph and ticket identities intact.

[Qualification matrix](elims-qualification.json) joins the approved plan to the 26 published leaves by ISSUE number and GitHub number. All 26 Dependencies fields matched the pinned plan at inspection. Recheck before scheduling. Primary means completion responsibility, support is not a second completion. ISSUE-303 and ISSUE-326 have no primary AC or OC. Preserve their decomposition and integration work. #142 goes first even though #158 has no graph predecessor.

Read each AC with both the SPEC minimum and every mapped artifact tuple (type, boundary, output). Apply the plan's leaf evidence contract as well. Require a revised brief and recorded human profile exception for any permitted reduction. No exception to mandatory invariants. OC-1 and OC-2 extend across all credential-bearing jobs. Resolve main to an immutable trusted SHA before use. No test run or workflow activation follows from this mapping.

### eLIMS integration and January checks

The owner authorized early integration of the three implementation tickets before full qualification. The [original local proposal](https://github.com/FabienMeyer/engineering-factory/blob/5da385b78e1cd48ccdbb3d5306f2db2a63336bf6/docs/baseline/migration.md#first-implementation-scope-pending-owner-authorization) remains available for historical scope. This decision applies to the two eLIMS merges below. Engineering Factory PR #2 remains a documentation draft.

| eLIMS change | Merged revision | Evidence available |
| --- | --- | --- |
| [PR #181](https://github.com/FabienMeyer/elims/pull/181) · #158 and #159 | `9e3d07ebcea5e59d6b8c7d088063f9945062e173` | Eight files. 41 audit tests and two additional checks covering the audit entry point and 11 simulated routing cases. |
| [PR #182](https://github.com/FabienMeyer/elims/pull/182) · #160 | `b9a466b0a29b5c08f8134a5165a40af4829498fe` | One script. 137 offline checks of synthetic exchanges, errors and receipts. The default output is a template. |

All nine files in the [combined comparison](https://github.com/FabienMeyer/elims/compare/a67c8f0f7baaf59d3020611f4f87fc9ad1568251...b9a466b0a29b5c08f8134a5165a40af4829498fe) matched the locally checked blobs. The 180 passing cases came from a partial checkout. The 11 scenarios are included in the two additional checks. Only the 41 audit tests are in the merged test module. Preserve the external fixtures and logs with the local delivery archive. The 18 eLIMS workflows remained disabled at the post-merge check.

### January verification sequence

The owner deferred real platform tests until returning in January. No test is scheduled automatically. Bind evidence to the exact candidate and retain the [eight ticket checks](spec-003-traceability.md#definition-and-invocation-review) and [full evidence contracts](elims-qualification.json).

| Ticket | Remaining verification | Hold condition |
| --- | --- | --- |
| [#158](https://github.com/FabienMeyer/elims/issues/158) · AC-19, AC-20 | Recheck the full plugin tree with positive and negative controls. Confirm the client version matches the reserved command list and accepted fields. | Missing rule coverage or a diagnostic without the affected file and rule. |
| [#159](https://github.com/FabienMeyer/elims/issues/159) · AC-22 | Verify both status names in the actual client. Capture a Chapter 6 dry-run log showing caller, count, anchor and verifier order. Check that missing human-only results pause planning without publication. | A client intercepts the legacy name, a duplicate or missing electronics review occurs, or restricted work proceeds without its required result. |
| [#160](https://github.com/FabienMeyer/elims/issues/160) · AC-34 | Before the single authorized session, verify the installed client version, event format, isolation, budget, candidate and protected receipt directory. Preserve the reviewed result in the delivery receipt. | An ambiguous exchange stays inconclusive. Never retry automatically. If invocation succeeds, report the finding to the owner and retain static enforcement. |

At reconciliation all 26 leaves were open. Keep #167 dependent on all six predecessors. Keep [#142 qualification](g1-reference-review.md#qualification-revision-for-issue-301) at `a67c8f0` and track hosted cancellation and the authenticated feature receipt separately. Neither merge establishes G1 acceptance.

## G2 candidate record

The inventory below applies to the historical SHA. [G2 impact](g1-reference-review.md#g2-impact) records the new module dependency at the merged revision.

This is a proposed ledger entry for EF-NORM-S7-23-01 and EF-NORM-S7-30-01. No source has moved. The audit names a candidate for investigation. G1 trust and recovery evidence, R10 and bounded authorization still apply.

| Field | Evidence or open disposition |
|---|---|
| Component | eLIMS [session_stream.authored_strings](https://github.com/FabienMeyer/elims/blob/77522f62c591793031af76857e43702f616854c5/.claude/skills/sw-factory/skills/shared/scripts/session_stream.py) at 77522f62c591793031af76857e43702f616854c5 |
| Current authority | eLIMS retains source, tests and behavior. Contract version, destination release and accepted transfer are unset. |
| Confirmed direct callers | [learn.extract_stream](https://github.com/FabienMeyer/elims/blob/77522f62c591793031af76857e43702f616854c5/.claude/skills/sw-factory/skills/shared/scripts/learn.py#L98-L105) and [follow_ups.extract_stream](https://github.com/FabienMeyer/elims/blob/77522f62c591793031af76857e43702f616854c5/.claude/skills/sw-factory/skills/shared/scripts/follow_ups.py#L127-L134). Two callers inside one project count as one prospective consumer. |
| Source dependencies | The parser imports Python standard library facilities. Consumer-specific extraction, issue handling and learning policy remain outside its boundary. |
| Existing tests | [Three parser tests](https://github.com/FabienMeyer/elims/blob/77522f62c591793031af76857e43702f616854c5/.claude/skills/sw-factory/skills/shared/tests/test_session_stream.py) inspected as text. They establish intended examples. No execution or independent result is recorded. |
| Rights | The [eLIMS license](https://github.com/FabienMeyer/elims/blob/77522f62c591793031af76857e43702f616854c5/LICENSE) and [Factory license](../../LICENSE) have identical MIT text at the eLIMS pin and Factory c695654. The [plugin metadata](https://github.com/FabienMeyer/elims/blob/77522f62c591793031af76857e43702f616854c5/.claude/skills/sw-factory/.claude-plugin/plugin.json) declares MIT. Retain the copyright and permission notices for copies or substantial portions. |
| Unresolved rights | Verify provenance and notices for the exact files, test fixtures, dependencies and distribution contents. The two root licenses do not determine SDK, research corpus or third-party rights. |
| Rollback | The source SHA above identifies behavior for comparison. No consumer artifact pin exists in this record. Require immutable old and new references, tested restoration and ownership evidence before cutover. |

### Compatibility review

The generator traverses string values in decoded events. Its name does not guarantee author identity. Output can include metadata, unknown tool results and malformed lines. Treat every value as untrusted. Never infer approval or permission to create issues from a parsed string.

| Independent fixture | Expected observation at the pinned revision |
|---|---|
| Assistant text, notification and final result | Preserve marker values in encounter order. Compare the complete sequence separately from marker presence. |
| Agent and Task results | Retain subagent content for each recognized name. Existing tests explicitly exercise Agent. Include Task separately. |
| Known non-agent result alongside ordinary text | Omit the known tool result and duplicated raw output. Keep unrelated message text. |
| Unknown result ID or result preceding the tool declaration | Preserve unknown content as untrusted input. Later declarations cannot retroactively filter earlier output. |
| Plain malformed line and valid non-object JSON | Preserve the raw undecodable line. For decoded lists visit string values in order. Exclude numeric and boolean values. |
| Repeated identical strings and two separate streams | Compare multiplicity as well as order. Tool mappings must not leak between invocations. |

The existing presence test converts results to a set, so it cannot establish sequence or multiplicity. For qualification, compare independent expected sequences with both versions and inspect both caller outputs using synthetic fixtures. Record any proposed behavior change separately. Reject a transfer if compatibility, notice retention, authority, or rollback cannot be demonstrated. Do not copy historical logs or consumer material into the distribution.
