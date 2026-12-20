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

Checks executed before commit: 221 parsed source IDs, 221 unique domain assignments, no missing assignment. Independent semantic review remains pending.
