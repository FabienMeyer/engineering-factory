# v0.3 audit reconciliation

Source: docs/audits/2026-12-17-factory-v0.3-audit.md. Original seven-document archive unavailable. These are audit-derived mappings, not verbatim original requirements. Historical implementation statuses are not live verification. Each mapping is non-exhaustive and provisional.

| Original FR | Original decision mapping | Historical audit status | Later decision references |
|---|---|---|---|
| FR-001 Autonomy | DEC-001 | Partial | S3-01 S2-03 |
| FR-002 Governance | DEC-002 | Partial | S3-02 S3-03 S3-04 S7-55 |
| FR-003 Lifecycle | DEC-003 | Partial | S2-01 S2-02 S2-03 |
| FR-004 Composition | DEC-004 | Partial | S2-04 S2-05 S2-06 |
| FR-005 Configuration | DEC-005 | Partial | S1-06 S3-05 S6-06 |
| FR-006 Deployment/recovery | DEC-006 | Partial | S4-03 S4-04 S4-14 |
| FR-007 AI execution | DEC-007 | Partial | S4-06 S5-01 S5-02 S5-08 |
| FR-008 Environment | DEC-008 | Partial | S6-01 S6-04 S6-05 |
| FR-009 Control Center | DEC-009 | Absent | S6-09 S6-10 S6-11 |
| FR-010 Security | DEC-010 | Partial, blocks activation | S3-06 S3-07 S3-08 S3-12 S3-13 |
| FR-011 Knowledge | DEC-011 | Partial | S5-09 S5-15 |
| FR-012 Independent evaluation | DEC-012 | Partial | S3-12 S7-19 |
| FR-013 Improvement | DEC-013 | Partial | S4-23 S6-24 |
| FR-014 Product | DEC-014 | Partial | S1-10 S7-54 S7-68 |
| FR-015 Platform | DEC-005, DEC-010, DEC-014 | Partial | S1-05 S4-12 S6-13 S7-28 |
| FR-016 Migration | DEC-005, DEC-010, DEC-014 | Absent | S7-30 S7-33 |
| FR-017 Identity | DEC-005, DEC-010, DEC-014 | Partial, effective credentials unverified | S3-06 S7-15 |
| FR-018 Documentation | DEC-005, DEC-010, DEC-014 | Partial | S6-40 S7-34 |

No original obligation is superseded by this mapping. FR-009 and FR-016 were absent at audit; other FRs partial. Release requires two distinct qualified Factory consumers; SDK use alone does not qualify. R01 retains the limits of historical fidelity without requiring the original ZIP for G0.


## Direct coverage review

Derived from sections 3 and 10 of the [audit](../audits/2026-12-17-factory-v0.3-audit.md). These proposed links preserve source scope. eLIMS examples do not demonstrate general Factory behavior. Read the linked EF checks together. All dispositions remain unassessed pending evidence and independent review.

| Audit target | Catalogue controls | Proposed closure check |
|---|---|---|
| FR-001 Autonomy | EF-NORM-S3-01-01, EF-NORM-S2-03-01, EF-GOV-010 | Vary one control dimension at a time. A different operating mode must not weaken authority or mandatory gates. |
| FR-002 Governance | EF-GOV-001, EF-GOV-003, EF-GOV-004, EF-GOV-007, EF-GOV-008, EF-SEC-006, EF-NORM-S3-02-01, EF-NORM-S3-03-01 | Test genuine owner approval, automation, stale content, unauthorized notes and an understated plan against the same revision. |
| FR-003 Lifecycle | EF-NORM-S2-01-01, EF-NORM-S2-02-01, EF-NORM-S2-03-01, EF-MET-006 | Compare a small and complex task. Retain mandatory chapters and ordered Chapter 6 in the eLIMS profile. |
| FR-004 Composition | EF-NORM-S2-04-01, EF-NORM-S2-05-01, EF-NORM-S2-06-01, EF-MET-005, EF-MET-007, EF-RUN-002 | Reproduce effective role, skill, tool and hook hashes. Reject incompatible composition and retain aliases. |
| FR-005 Configuration | EF-NORM-S1-06-01, EF-NORM-S3-05-01, EF-NORM-S6-06-01 | Trace every setting to its layer. Hold ambiguous precedence pending R02. |
| FR-006 Deployment/recovery | EF-NORM-S4-04-01, EF-NORM-S4-13-01, EF-REC-001, EF-REC-003, EF-REC-006, EF-REC-010 | Interrupt competing writes and lose the remote receipt. Recover a consistent journal without repeating a completed mutation. |
| FR-007 AI execution | EF-RUN-001, EF-RUN-007, EF-NORM-S3-16-01, EF-NORM-S5-04-01, EF-NORM-S5-08-01, EF-AI-003 | Demonstrate scoped serialization, suspension, validated local suitability and explicit paid authorization. R09 limits cross-installation claims. |
| FR-008 Environment | EF-NORM-S6-03-01, EF-NORM-S6-04-01, EF-NORM-S6-05-01, EF-NORM-S6-07-01, EF-DEP-001, EF-DEP-002 | Compare clean and existing installs, missing grants, drift, interrupted setup, governed repair and rollback on each claimed platform. |
| FR-009 Control Center | EF-UX-001, EF-UX-002, EF-NORM-S6-14-01, EF-NORM-S6-19-01 | Compare Observe with the authoritative journal through disconnect and recovery. Require read-only credentials. R03 retains the GUI scope question. |
| FR-010 Security | EF-SEC-001, EF-SEC-008, EF-SEC-009, EF-SEC-010, EF-SEC-011, EF-SEC-018, EF-PUB-001, EF-PUB-005 | Require isolation, trusted code, independent output control and rejected-bundle evidence. R04 and R08 remain open. |
| FR-011 Knowledge | EF-NORM-S5-15-01, EF-NORM-S5-24-01, EF-KNW-001, EF-KNW-002 | Exercise supersession, sharing revocation and stale analysis on two isolated projects. |
| FR-012 Independent evaluation | EF-ASR-001, EF-ASR-003, EF-ASR-004, EF-ASR-005, EF-NORM-S3-13-01, EF-NORM-S7-21-01 | Carry protected evaluation through the publication decision. Preserve positive controls, timing, refusal reasons and contained rollback. |
| FR-013 Improvement | EF-NORM-S4-23-01, EF-NORM-S6-24-01, EF-AI-001 | Schedule passive collection and confirm no automated proposal, experiment or spending. |
| FR-014 Product | EF-NORM-S1-10-01, EF-NORM-S7-54-01, EF-NORM-S7-68-01, EF-NORM-S6-40-01 | Check a single release in two materially different real projects, including shared premium contention and private data isolation. Keep project-specific physical acceptance with the project owner. |
| FR-015 Platform | EF-NORM-S6-13-01, EF-OPS-003, EF-OPS-005 | Confirm GitHub behavior and typed failures. GitLab remains unverified and OpenProject deferred. |
| FR-016 Migration | EF-NORM-S7-29-01, EF-NORM-S7-30-01, EF-NORM-S7-33-01, EF-MIG-001, EF-MIG-006 | Follow one component to one consumer release, verify ownership transfer and recover the prior pin. |
| FR-017 Identity | EF-NORM-S3-06-01, EF-NORM-S7-15-01, EF-SEC-014, EF-SEC-017, EF-GOV-005 | Check actual Project access, separation, expiry, rotation failure, recovery and revocation without fallback to a retired credential. |
| FR-018 Documentation | EF-NORM-S6-40-01, EF-NORM-S7-34-01, EF-ASR-009, EF-SEC-019, EF-PUB-006, EF-REC-014 | Trace documentation from strict builds to credential-free preview, disclosure review, authorized release and restoration. |

## Supplementary session mapping

The supplied working reconstruction lists 33 candidate FR-to-session associations, without selecting individual decision IDs. Thirty were already reachable by a direct session decision or through a directly mapped EF record. The following proposed links fill the remaining session references. They indicate relevance only. They do not extend the historical requirements or establish provider qualification.

| Target | Session link | Interpretation |
|---|---|---|
| FR-002 Governance | S7-55 | Bounded authorization connects actor, permitted action and revision to the governance review. |
| FR-015 Platform | S1-05 | Extension trust applies when a platform integration is supplied as an extension. |
| FR-015 Platform | S4-12 | Neutral execution adapters are relevant at the provider boundary. Provider field ownership and failure behavior remain separate controls. |

The reconstruction calls FR-006 “Deployment and recovery”, FR-014 “Product portability” and FR-015 “Platform integration”. Keep the original FR keys and shorter audit labels. Preserve the more detailed security and identity qualifications in the audit table. The attachment's preliminary requirements.json lists historical targets. The current catalogue retains the 318 normalized EF records.
