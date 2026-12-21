# eLIMS #142 — output coverage and evidence plan

See the [post-merge comparison](g1-reference-review.md) before using this historical inventory. The selectors below describe the original base.

Documentation only. R08 remains open. This review grants no ownership, runner change, workflow edit or execution permission. The [audit](../audits/2026-12-17-factory-v0.3-audit.md) sections 9–10 and [published leaf](https://github.com/FabienMeyer/elims/issues/142) define the comparison. All line references below use eLIMS commit 77522f62c591793031af76857e43702f616854c5. Locations identify inspection points, not findings of actual disclosure.

## Boundary inventory

The ticket names redact.py, afk_delivery.py, run_manifest.py, session_stream.py and tests/test_redact.py under the shared plugin tree. The promised outcome covers all outgoing data. Distinguish files inside that ownership list from adjacent writers and final upload selection. Resolve missing ownership by approved expansion or serialized companion work before declaring coverage.

| Inspection point under skills/shared/scripts | Evidence to retain | Ticket scope |
|---|---|---|
| afk_delivery.py 425–427, 475, 637, 803 | Raw stream, rendered report, note, follow-up comment and saved report inspected independently | Listed |
| run_manifest.py 87–88, 139 | Event append, intermediate snapshot and final state all checked. Previous manifest stays readable | Listed |
| session_stream.py and redact.py | Parser and shared filter behavior, including boundaries between chunks. Inspect consumers independently | Listed |
| run_check.py 89, 244, 266 | Existing filter, command log and cached result. Trace cache consumers before deciding whether cached data can leave the runner | Outside list |
| afk_planning.py 183, 236–243, 446–447 | Shared session output, issue body, question note and step summary | Outside list |
| afk_feature.py 130, 160, 170–174, 226–227, 241–242 | Shared session output, PR body, tracking note, readiness output and step summary. Verify readiness remains a typed boolean | Outside list |

The scripts above are relative to .claude/skills/sw-factory/. Include command errors, receipt files, simulated outbound bodies and every selected file even where a specific writer has yet to be identified. For every excluded path retain a reason and the evidence that it is unreachable. A missing inventory entry is an open check.

| Pinned workflow under .github/workflows | Selection condition | Selected directory |
|---|---|---|
| elims-delivery.yml 109–113 | `always()` | artifacts/afk-delivery/ |
| elims-planning.yml 99–103 | `always()` | artifacts/afk-planning/ |
| elims-feature.yml 84–88 | `always()` and readiness true | artifacts/afk-feature/ |

Review the owner-local upload path separately. A runner failure alone does not demonstrate suppression. For feature runs check both readiness states. A false readiness result cannot demonstrate protection when readiness is true.

## Proposed offline observations

Use trusted-base evaluation and frozen synthetic fixtures only. Capture base and candidate SHAs, fixture digest, environment, exact commands, writer, output type, selection outcome, reason and evidence digest. Attach the results to ISSUE-301 in the [leaf matrix](elims-qualification.json). Each applicable writer and upload path needs positive and negative controls.

| Case | Required observation | Related controls |
|---|---|---|
| Known synthetic values and all three pattern families, contiguous and split across chunks | Replacement before persistence or simulated dispatch. Inspect resulting bytes and outbound bodies independently | AC-10, AC-32, EF-SEC-004, EF-SEC-007 |
| Repeated filtering and benign text | Identical result on a second pass, unchanged benign bytes and readable structured outputs | CC-301-02, CC-301-03 |
| Residual synthetic value after the writer filter | Independent scanner blocks the chapter. Zero publishable outputs from the rejected set. Only a sanitized blocker outside that set | EF-SEC-011, EF-SEC-018 |
| Normal exit, failure and cancellation | Repeat residual and clean cases across all three selectors. Rejected directories remain excluded even during finalization | EF-NORM-S7-13-01, EF-SEC-018 |
| Offline compatibility and rollback | No model or network call by the filter. Preserve existing manifest reads. Retain core, plugin, deterministic and strict documentation results and isolated revert evidence with publication suspended | CC-301-04, EF-REC-013, EF-ASR-006 |

All cases are unassessed. Independent scan evidence cannot establish credential isolation. Retain the separate AC-1/2 boundary. Feature acceptance remains governed by R13.
