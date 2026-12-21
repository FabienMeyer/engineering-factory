# Governance and security — normalization increment 02

Derived from session 3 decisions. Proposed requirements, not new approvals. Existing SPEC/PRD mappings remain authoritative historical obligations. The [consolidated catalogue](requirements.json) retains these 19 IDs alongside the earlier controls. See [overlap findings](semantic-review.md) before counting coverage. No product verification is claimed.

| ID | Source | Requirement | Verification scenario |
|---|---|---|---|
| EF-NORM-S3-01-01 | S3-01 | Autonomy level shall not grant permissions. | Change autonomy level without changing authorization; effective permissions remain identical. |
| EF-NORM-S3-02-01 | S3-02 | Each privileged action shall require role, contextual and scoped capability authorization. | Reject action when any required authorization dimension is absent. |
| EF-NORM-S3-03-01 | S3-03 | Effective risk shall not be lower than risk derived from actual changes. | Declare low risk and introduce protected change; stricter gate applies. |
| EF-NORM-S3-04-01 | S3-04 | Human approvals shall bind the approved action and content revision. | Modify approved content; approval becomes stale. |
| EF-NORM-S3-05-01 | S3-05 | Conflicting policy restrictions shall resolve to the most restrictive applicable permission. | Combine permit and mandatory deny; action denied. |
| EF-NORM-S3-06-01 | S3-06 | Automation identity shall be distinct from authorized human approvers. | Automation attempts approval; gate remains invalid. |
| EF-NORM-S3-07-01 | S3-07 | Publication credentials shall be inaccessible to untrusted execution. | Synthetic credential isolation test across environment, files and processes. |
| EF-NORM-S3-08-01 | S3-08 | Execution shall be admitted only to an isolation profile qualified for its risk. | Request unsupported isolation; execution held. |
| EF-NORM-S3-09-01 | S3-09 | Tools and network destinations shall be restricted by effective policy. | Attempt unauthorized tool and destination; both blocked. |
| EF-NORM-S3-10-01 | S3-10 | Threat register shall record threats, mitigations and verification status. | Review changed trust boundary against register and test references. |
| EF-NORM-S3-11-01 | S3-11 | Extension trust shall bind exact version and permitted responsibility. | Replace trusted extension version; prior trust does not transfer. |
| EF-NORM-S3-12-01 | S3-12 | Mandatory assurance shall execute independently of candidate-controlled evaluator changes. | Tamper with candidate evaluator; trusted oracle detects seeded failure. |
| EF-NORM-S3-13-01 | S3-13 | External publication shall require trusted validation of candidate, authority and intended effect. | Change candidate after authorization; publication blocked. |
| EF-NORM-S3-14-01 | S3-14 | Derived artifacts shall inherit applicable source data restrictions. | Derive artifact from restricted input; unauthorized export denied. |
| EF-NORM-S3-15-01 | S3-15 | Retention policy shall apply to source data and derivatives. | Expire fixture data; verify configured deletion and documented exceptions. |
| EF-NORM-S3-16-01 | S3-16 | Emergency suspension shall prevent new affected operations and require reconciliation of in-flight effects. | Suspend during operation; no new operation admitted; uncertain effect reconciled. |
| EF-NORM-S3-17-01 | S3-17 | Uncertain external effects shall be reconciled before retry. | Interrupt after remote effect before receipt; no duplicate effect. |
| EF-NORM-S3-18-01 | S3-18 | Mandatory security invariants shall not be bypassed by exceptions. | Submit waiver for mandatory invariant; reject. |
| EF-NORM-S3-19-01 | S3-19 | Audit records shall preserve structured, redacted event provenance in protected storage. | Inject secret and unauthorized journal modification; verify redaction and integrity controls. |
