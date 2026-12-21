# ADR-003 reconciliation

Pinned source: eLIMS ADR-003 at 77522f62c591793031af76857e43702f616854c5. Accepted frontmatter; pending approval wording in body. No new approval inferred.

| Source decision | Retained obligation | Architecture decisions | Direct catalogue links | Qualification |
|---|---|---|---|---|
| ADR-003.1 | Separate session and trusted publication jobs; read-only session GitHub access; validated redacted bundle | S3-06, S3-07, S7-14 | EF-PUB-003, EF-PUB-004 | Job isolation and artifact validation |
| ADR-003.2 | App preferred, qualified dedicated bot fallback; automation excluded from human gate owners; no workflow permission | S3-06, S7-15 | EF-SEC-014, EF-SEC-017 | Provider identity and scope tests |
| ADR-003.3 | Trusted base code and read-only plugin/hooks; privileged jobs never execute candidate code | S3-08, S3-12 | EF-SEC-008, EF-SEC-015 | Candidate tampering tests |
| ADR-003.4 | Authenticated human action bound to approved digest | S3-02, S3-04 | EF-GOV-007 | Forged and stale gate rejection |
| ADR-003.5 | Enforce write scope; only declared owner-approved infrastructure factor lifts protected-path block | S3-03, S3-05 | EF-GOV-009 | Protected path and derived risk tests |
| ADR-003.6 | Redacted durable manifest ref; resume retains attempt; explicit retry increments | S3-17, S4-13, S7-18 | EF-REC-008 | Fault injection and compatibility |
| ADR-003.7 | Separate session, gates, publication and checkpoint responsibilities across runners | S4-01, S7-17 | EF-MIG-004 | Module contracts and trust boundaries |
| ADR-003.8 | Preserve CLI stream adapter and Python harness; no new framework for eLIMS | S4-12, S4-19 | EF-MIG-005 | Adapter regression |

Open reconciliation: model OAuth in session versus secret-bearing jobs never running candidate code; qualify actual isolation before activation. Legacy warning/flag-off modes are nonpublishing compatibility only under the later architecture. No credential migration, branch protection changes or runtime activation authorized by this document. All qualification remains unassessed.

## Reading the direct links

The [historical ADR](https://github.com/FabienMeyer/elims/blob/77522f62c591793031af76857e43702f616854c5/docs/decisions/accepted/ADR-003-trusted-runner-and-credential-split.md) and the [qualification revision](https://github.com/FabienMeyer/elims/blob/a67c8f0f7baaf59d3020611f4f87fc9ad1568251/docs/decisions/accepted/ADR-003-trusted-runner-and-credential-split.md) contain identical ADR text. The numbered keys above follow the [index](traceability.json). All 18 session links and 11 direct [catalogue](requirements.json) links resolve in both directions.

A direct link identifies one part of the evidence. For ADR-003.5, read EF-GOV-009 alongside the write-scope and risk checks in [SPEC-003](spec-003-traceability.md). Permission to change a protected path leaves the feature acceptance decision outstanding. For ADR-003.6, EF-REC-008 covers the stored manifest. EF-REC-007 separately checks attempt identity across resume and explicit retry.

The [audit coverage table](v03-audit-traceability.md#direct-coverage-review) also matched the catalogue and reciprocal index across all 90 direct links for FR-001 through FR-018. Historical coverage does not establish a current product result.
