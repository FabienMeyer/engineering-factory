# Decision obligation index

The JSON index assigns a stable provisional seed to every decision. It is bidirectional by construction: each seed names its source decision and each source has exactly one seed. This is inventory coverage, not semantic completeness. Atomic requirements may split or combine seeds with explicit links. No seed supersedes an original obligation.

| Domain | Seeds |
|---|---:|
| PRD | 11 |
| MET | 13 |
| GOV | 5 |
| SEC | 11 |
| ASR | 23 |
| PUB | 1 |
| REC | 3 |
| RUN | 16 |
| OPS | 16 |
| AI | 6 |
| CTX | 2 |
| KNW | 11 |
| SDK | 4 |
| RES | 3 |
| QUAL | 8 |
| DEP | 13 |
| UX | 18 |
| REL | 2 |
| MIG | 23 |
| INT | 15 |
| PLAN | 17 |
| Total | 221 |

## From a decision to its checks

Find the decision in the [register](decisions.md). Use its key in the [graph](traceability.json) to distinguish the inventory seed from the requirements. For example, S3-07 has one seed, EF-DER-S3-07. Its first requirement is EF-NORM-S3-07-01. The table below lists the five additional requirements. Read each record's criterion and check in the [catalogue](requirements.json).

For the reverse lookup, start at the verification key. V-SEC-001 leads to EF-SEC-001, which cites S3-06, S3-07 and S7-14. Count this as one requirement with three decision links. Review the [overlap rules](semantic-review.md) before combining evidence.

| Session | Decisions | Decision links to requirements | Distinct requirements in scope | Decisions with additional requirements |
| --- | ---: | ---: | ---: | ---: |
| S1 | 11 | 11 | 11 | 0 |
| S2 | 13 | 22 | 22 | 5 |
| S3 | 19 | 63 | 56 | 14 |
| S4 | 24 | 56 | 54 | 12 |
| S5 | 34 | 46 | 43 | 11 |
| S6 | 45 | 57 | 53 | 8 |
| S7 | 75 | 120 | 114 | 18 |
| All sessions, deduplicated | 221 | 375 | 318 | 68 |

The distinct requirement count is local to each row. Some requirements span sessions. Across the catalogue, 268 requirements cite a single decision and 50 cite multiple decisions.

## Additional requirements by decision

Each decision has its own EF-NORM record, including the 153 decisions absent from this table. The 154 additional links below identify 97 distinct requirements. Read these rows as a view of the graph at [3064907](https://github.com/FabienMeyer/engineering-factory/tree/3064907ba77a626d660ed33840406d2d889b6c88/docs/baseline). Preserve the graph and catalogue as the lookup sources when a mapping changes.

### Session 2

| Decision | Additional requirement IDs |
| --- | --- |
| S2-03 | EF-GOV-010, EF-MET-006 |
| S2-05 | EF-MET-001, EF-MET-002, EF-MET-005, EF-MET-007 |
| S2-06 | EF-MET-003 |
| S2-08 | EF-RUN-002 |
| S2-10 | EF-ASR-008 |

### Session 3

| Decision | Additional requirement IDs |
| --- | --- |
| S3-01 | EF-GOV-010 |
| S3-02 | EF-GOV-001, EF-GOV-004, EF-GOV-008 |
| S3-03 | EF-GOV-003, EF-GOV-009, EF-SEC-006 |
| S3-04 | EF-GOV-001, EF-GOV-002, EF-GOV-007 |
| S3-05 | EF-GOV-001, EF-SEC-003, EF-SEC-006 |
| S3-06 | EF-GOV-005, EF-SEC-001, EF-SEC-014 |
| S3-07 | EF-SEC-001, EF-SEC-002, EF-SEC-012, EF-SEC-016, EF-SEC-019 |
| S3-09 | EF-MET-002, EF-SEC-002, EF-SEC-003, EF-SEC-005 |
| S3-12 | EF-ASR-001, EF-ASR-002, EF-ASR-007, EF-PUB-001, EF-SEC-008, EF-SEC-015 |
| S3-13 | EF-PUB-001, EF-PUB-002, EF-PUB-003, EF-PUB-004, EF-PUB-005, EF-SEC-018 |
| S3-14 | EF-SEC-013 |
| S3-16 | EF-GOV-006 |
| S3-17 | EF-REC-001, EF-REC-004, EF-REC-006 |
| S3-19 | EF-SEC-004, EF-SEC-007 |

### Session 4

| Decision | Additional requirement IDs |
| --- | --- |
| S4-01 | EF-MIG-004 |
| S4-03 | EF-RUN-004, EF-RUN-005, EF-RUN-010 |
| S4-06 | EF-RUN-001, EF-RUN-007 |
| S4-07 | EF-RUN-008 |
| S4-11 | EF-RUN-002, EF-RUN-003, EF-RUN-009, EF-SEC-009, EF-SEC-010 |
| S4-12 | EF-MIG-005 |
| S4-13 | EF-REC-003, EF-REC-004, EF-REC-006, EF-REC-007, EF-REC-008, EF-REC-009 |
| S4-14 | EF-REC-001, EF-REC-002, EF-REC-005, EF-REC-010, EF-REC-011 |
| S4-17 | EF-OPS-001, EF-OPS-002, EF-OPS-004, EF-REC-002 |
| S4-18 | EF-ASR-004 |
| S4-19 | EF-MIG-005 |
| S4-22 | EF-ASR-003, EF-ASR-006 |

### Session 5

| Decision | Additional requirement IDs |
| --- | --- |
| S5-02 | EF-AI-003 |
| S5-05 | EF-CTX-001 |
| S5-06 | EF-CTX-001 |
| S5-08 | EF-AI-002, EF-RUN-001 |
| S5-09 | EF-KNW-001 |
| S5-10 | EF-KNW-001 |
| S5-12 | EF-KNW-001 |
| S5-15 | EF-KNW-002 |
| S5-20 | EF-KNW-003 |
| S5-32 | EF-MET-004 |
| S5-33 | EF-AI-001 |

### Session 6

| Decision | Additional requirement IDs |
| --- | --- |
| S6-03 | EF-DEP-001 |
| S6-09 | EF-UX-001, EF-UX-002 |
| S6-13 | EF-OPS-003, EF-OPS-005 |
| S6-14 | EF-UX-001, EF-UX-002 |
| S6-28 | EF-DEP-002 |
| S6-29 | EF-DEP-002 |
| S6-34 | EF-DEP-001 |
| S6-40 | EF-ASR-009, EF-SEC-019 |

### Session 7

| Decision | Additional requirement IDs |
| --- | --- |
| S7-04 | EF-MET-005 |
| S7-11 | EF-MIG-001 |
| S7-13 | EF-SEC-004, EF-SEC-007, EF-SEC-011, EF-SEC-018 |
| S7-14 | EF-PUB-004, EF-PUB-005, EF-SEC-001, EF-SEC-008, EF-SEC-009, EF-SEC-010 |
| S7-15 | EF-GOV-005, EF-SEC-014, EF-SEC-017 |
| S7-17 | EF-MET-003, EF-MET-006, EF-MIG-004, EF-RUN-006 |
| S7-18 | EF-REC-001, EF-REC-003, EF-REC-006, EF-REC-007, EF-REC-012, EF-REC-013 |
| S7-19 | EF-ASR-001, EF-ASR-007, EF-PUB-001 |
| S7-20 | EF-ASR-004, EF-ASR-005 |
| S7-21 | EF-MIG-002, EF-MIG-003, EF-REC-014 |
| S7-23 | EF-MIG-001 |
| S7-28 | EF-OPS-003, EF-OPS-005 |
| S7-30 | EF-MIG-001, EF-MIG-006 |
| S7-33 | EF-MIG-006 |
| S7-34 | EF-ASR-009, EF-PUB-006, EF-REC-014 |
| S7-37 | EF-PUB-006 |
| S7-60 | EF-ASR-003 |
| S7-63 | EF-ASR-005 |

## Verification scope

All 221 seed IDs and summaries matched the [seed inventory](decision-obligation-index.json) and register. Counts matched all 21 domains. For each decision, removing the seed from its EF neighbors produced exactly the catalogue records citing that decision. Each reverse decision set matched, and every requirement linked back from its verification key. These checks establish structural consistency. The [independent G0 review](verification.md#independent-g0-review) retains its original scope. Product checks remain unassessed.
