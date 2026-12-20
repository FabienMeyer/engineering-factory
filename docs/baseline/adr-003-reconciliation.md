# ADR-003 reconciliation

Pinned source: eLIMS ADR-003 at 77522f62c591793031af76857e43702f616854c5. Accepted frontmatter; pending approval wording in body. No new approval inferred.

| Source decision | Retained obligation | Architecture decisions | Qualification |
|---|---|---|---|
| 1 | Separate session and trusted publication jobs; read-only session GitHub access; validated redacted bundle | S3-06, S3-07, S7-14 | Job isolation and artifact validation |
| 2 | App preferred, qualified dedicated bot fallback; automation excluded from human gate owners; no workflow permission | S3-06, S7-15 | Provider identity and scope tests |
| 3 | Trusted base code and read-only plugin/hooks; privileged jobs never execute candidate code | S3-08, S3-12 | Candidate tampering tests |
| 4 | Authenticated human action bound to approved digest | S3-02, S3-04 | Forged and stale gate rejection |
| 5 | Enforce write scope; only declared owner-approved infrastructure factor lifts protected-path block | S3-03, S3-05 | Protected path and derived risk tests |
| 6 | Redacted durable manifest ref; resume retains attempt; explicit retry increments | S3-17, S4-13, S7-18 | Fault injection and compatibility |
| 7 | Separate session, gates, publication and checkpoint responsibilities across runners | S4-01, S7-17 | Module contracts and trust boundaries |
| 8 | Preserve CLI stream adapter and Python harness; no new framework for eLIMS | S4-12, S4-19 | Adapter regression |

Open reconciliation: model OAuth in session versus secret-bearing jobs never running candidate code; qualify actual isolation before activation. Legacy warning/flag-off modes are nonpublishing compatibility only under the later architecture. No credential migration, branch protection changes or runtime activation authorized by this document. All qualification remains unassessed.
