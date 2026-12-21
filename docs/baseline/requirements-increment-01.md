# Requirement normalization — first increment

Status: proposed derived requirements; not independently verified or a replacement for approved source obligations.

| ID | Decision sources | Requirement | Verification |
|---|---|---|---|
| EF-SEC-001 | S3-06, S3-07, S7-14 | Untrusted execution shall not receive publication credentials. | Inspect isolated process environment, filesystem and Git configuration; attempt prohibited writes using synthetic credentials. |
| EF-GOV-001 | S3-02, S3-04, S3-05 | Authorization shall bind authenticated actor, project, action, target and approved content revision. | Reject forged, unauthorized and stale approvals. |
| EF-ASR-001 | S3-12, S7-19 | Mandatory assurance shall use a trusted evaluator independent of candidate modifications. | Candidate modifies evaluator; trusted verification still detects seeded failure. |
| EF-REC-001 | S3-17, S4-14, S7-18 | Uncertain external effects shall be reconciled before retry. | Inject interruption after effect but before receipt; verify no duplicate mutation. |
| EF-RUN-001 | S4-06, S5-08 | Premium execution shall be admitted sequentially within the authorized coordination scope. | Concurrent requests across projects never overlap premium execution. |
| EF-CTX-001 | S5-05, S5-06 | Context assembly shall preserve mandatory inputs or explicitly block/decompose/reroute. | Exceed context budget and verify no silent omission. |
| EF-KNW-001 | S5-09, S5-10, S5-12 | Document extraction shall retain source revision and stable citation anchors. | Change source revision and verify stale extraction is not reused as current. |
| EF-MIG-001 | S7-11, S7-23, S7-30 | Capability ownership shall transfer only after qualified consumer cutover. | Inspect ownership ledger, immutable consumer pin, compatibility evidence and rollback test. |

All eight requirements are unassessed. Verification descriptions are proposed, not executed tests. Original obligations remain applicable until explicitly reconciled. This increment does not establish complete coverage of the 221 decisions.

Historical snapshot. The [consolidated catalogue](requirements.json) preserves these IDs. See [reconciliation](reconciliation.md) for remaining source gaps.
