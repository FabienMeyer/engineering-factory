# G1 reference review — eLIMS ISSUE-301

**Qualification revision confirmed. G1 remains open.** See the [owner decision](#qualification-revision-for-issue-301). This read-only follow-up is outside the accepted G0 snapshot. The [published ticket #142](https://github.com/FabienMeyer/elims/issues/142) is open. [PR #170](https://github.com/FabienMeyer/elims/pull/170) was already merged into eLIMS main at 2026-12-19T15:52:12Z. The merge and the ticket state are separate facts. Do not recreate the patch, close the ticket or advance its successors from the merge alone.

## Revision inventory

| Role | Git revision | Comparison |
|---|---|---|
| Historical base and observed integration/141-software-factory-v2-harness | [77522f6](https://github.com/FabienMeyer/elims/tree/77522f62c591793031af76857e43702f616854c5) | Same revision used by the audit and the PR base |
| Security report candidate | [9e936dd](https://github.com/FabienMeyer/elims/tree/9e936ddca3177834ff7d4ae9854e3d68e61be547) | Twelve changed files relative to the base. Eleven are listed in the security report. The remaining file is ISSUE-301.md |
| PR head | [6ebecee](https://github.com/FabienMeyer/elims/tree/6ebecee6d7fe2cd5a262bbda7925f46c8d12eac1) | Updates ISSUE-301.md and adds ISSUE-301-security.json relative to that candidate |
| Observed eLIMS main | [a67c8f0](https://github.com/FabienMeyer/elims/tree/a67c8f0f7baaf59d3020611f4f87fc9ad1568251) | Identical tracked file contents and modes to the PR head. Thirteen changed files relative to the integration base |

Compared complete recursive Git listings by path, blob ID and mode. File equivalence does not transfer a check or approval between commit identities. The integration branch still points to the historical base. Re-evaluate ancestry and the chosen reference before dependent work. No branch update is implied.

## Ownership and behavior

All five paths named in the ticket changed. Eight additional files changed: the planning and feature runners, three workflow definitions, the operations guide and two traceability records. The changed-file list in the [security report](https://github.com/FabienMeyer/elims/blob/a67c8f0f7baaf59d3020611f4f87fc9ad1568251/docs/product/traceability/ISSUE-301-security.json) covers the eleven non-traceability changes before the evidence commit. Reconcile the expanded ownership with an authorized plan revision. The diff alone cannot establish prior approval.

The [original sink inventory](redaction-review.md) describes the earlier base. At the merged revision, delivery, planning and feature each condition the final upload on `always()` and their own step's `artifacts_safe` output being true. [Runner finalization](https://github.com/FabienMeyer/elims/blob/a67c8f0f7baaf59d3020611f4f87fc9ad1568251/.claude/skills/sw-factory/skills/shared/scripts/afk_delivery.py#L376-L383) invokes the [scanner](https://github.com/FabienMeyer/elims/blob/a67c8f0f7baaf59d3020611f4f87fc9ad1568251/.claude/skills/sw-factory/skills/shared/scripts/redact.py#L165-L209) before setting the output. These are implementation observations. A separate trusted evaluation still needs to establish what can leave the runner under failure and cancellation.

[run_check.py](https://github.com/FabienMeyer/elims/blob/a67c8f0f7baaf59d3020611f4f87fc9ad1568251/.claude/skills/sw-factory/skills/shared/scripts/run_check.py#L89-L99) did not change. It retains its own filtering behavior. Check its command log, cached results and downstream consumers against the same synthetic fixtures before deciding whether any change is needed. No defect is inferred from an unchanged file alone.

## Evidence disposition

The [TRACE-301 record](https://github.com/FabienMeyer/elims/blob/a67c8f0f7baaf59d3020611f4f87fc9ad1568251/docs/product/traceability/ISSUE-301.md) reports implementation complete, a failing-first sequence and 36 focused cases passing after technical verification. It explicitly leaves hosted CI and feature acceptance pending. The [test module](https://github.com/FabienMeyer/elims/blob/a67c8f0f7baaf59d3020611f4f87fc9ad1568251/.claude/skills/sw-factory/skills/shared/tests/test_redact.py) contains 22 test function definitions including parameterized cases. The initial comparison was static. See the [authorized offline replay](#authorized-offline-replay) below.

| Ticket criterion | Reported evidence | Outstanding verification |
|---|---|---|
| CC-301-01 · AC-10 and AC-32 | Writer, comment, manifest, receipt, final scan and upload checks | Verify actual selected outputs with independent synthetic controls, including all three runners and the unchanged writer path |
| CC-301-02 | Split stream and restored session cases | Confirm reconstructed content, escaped data and cancellation selection against the frozen inventory |
| CC-301-03 | Repeated masking and harmless input controls | Compare benign bytes and repeat results on the exact assessed revision |
| CC-301-04 | Local process and socket guards reported | Verify the protected evaluator and offline evidence provenance |

The tracked merge tree contains no delivery receipt under the cited local artifact directory. That observation says nothing about protected storage elsewhere. The evidence record references rollback and operational results. Obtain the redacted receipt and its revision binding through an authorized location. Keep the [full contract](elims-qualification.json), including feature-level acceptance under R13. G0 acceptance in Engineering Factory cannot satisfy eLIMS acceptance.

## Containment snapshot

Individual GitHub workflow reads for all 18 definitions on eLIMS main returned `disabled_manually`. Separate queries returned zero queued and zero in-progress runs. Six runs associated with the merge SHA were dynamic dependency updates, not harness validation. The PR head query returned no runs. These observations cannot establish continuous suspension, absent credentials or a passing CI result. Recheck immediately before any separately authorized work.

The observed active ruleset 27844155 targets the default branch. It declares zero required approving reviews and an empty required status-check list. The main tree contains no CODEOWNERS file. The returned ruleset does not cover integration branches. No effective enforcement or identity privileges were tested. R04 and protected activation remain open.

All 26 tickets #142–167 were open at inspection. Dependency fields and the 89 completion and 224 evidence texts matched the pinned matrix. #143 and #144 depend on ISSUE-301. #158 remains a graph root. No schedule change follows from these reads.

## Decision before further work

Use the merged revision as the proposed subject of a read-only offline assessment. Keep the integration revision as the historical comparison. Do not treat the old branch as evidence that the fix is missing, or treat main as the newly approved integration base. Distinguish three decisions:

1. **Evidence assessment.** The limited offline replay is complete. Inspect outstanding protected receipts through an authorized channel. Compare results with the protected reference and require independent acceptance evidence. Stop on revision drift, missing isolation, external access requirements or any need to edit source.
2. **Integration alignment.** Determine how the existing merge is to be reflected in the feature plan before scheduling downstream work. No merge, branch update, issue closure or new implementation follows from this assessment.
3. **Feature acceptance.** Retain the critical package decision and exact leaf evidence under R13. The existing merge supplies neither a feature acceptance receipt nor a waiver.

## G2 impact

The [merged stream module](https://github.com/FabienMeyer/elims/blob/a67c8f0f7baaf59d3020611f4f87fc9ad1568251/.claude/skills/sw-factory/skills/shared/scripts/session_stream.py) now imports the local redaction module and adjusts the Python import search path. The text from the authored_strings definition to the end of file matches the historical revision. Its helper and surrounding module changed. Reassess dependencies, initialization behavior and the independent fixture suite before defining a transferable unit. Preserve redaction coverage and keep the two eLIMS callers within a single consumer claim.

## Authorized offline replay

**72 distinct cases passed on [eLIMS a67c8f0](https://github.com/FabienMeyer/elims/tree/a67c8f0f7baaf59d3020611f4f87fc9ad1568251)**, including the 36 focused cases reported by TRACE-301. The owner authorized this isolated execution of existing tests. The checks came from the assessed revision. This replay is independent of the earlier run, but the test oracle is candidate-supplied.

| Existing module | Passed |
|---|---:|
| test_redact.py | 36 |
| test_run_manifest.py | 7 |
| test_session_stream.py | 3 |
| test_follow_ups.py | 7 |
| test_learn.py | 9 |
| test_run_check.py | 10 |

### Isolation and inputs

- Linux x86-64, CPython 3.13.5, pytest 9.2.0, PyYAML 6.0.5 and Git 2.47.3. Dependencies and repository inputs were staged before each offline run. The isolated root excluded host home, workspace, procfs and credentials. Environment variables were cleared and replaced with a minimal set. Extra descriptors were closed, stdin disconnected, external pytest plugin autoload and bytecode writes disabled.
- The focused suite ran with a syscall allowlist. Negative controls confirmed denial of network and Unix sockets, child processes and program execution. Redaction fixtures supplied synthetic values. For run_check and the combined suite the isolated root used separate user, PID and network namespaces, retaining socket denial while allowing local Git and Python processes on temporary fixtures. No provider, remote Git operation, hosted workflow or model was invoked by the tests.
- All 44 final repository inputs matched pinned Git blob IDs before and after the combined run. The initial partial copy lacked the tracked mutation guard and lessons file. That expanded run produced 60 passes and two missing-file failures. After restoring both inputs from the same revision, all 62 passed. The ten run_check tests passed separately. No eLIMS source was edited.
- The combined suite passed twice in 3.21 and 2.63 seconds. Counts overlap. Timing describes pytest execution only and cannot satisfy AC-27. The final JUnit report contained 72 unique cases, zero skips, errors or failures.

Final pytest arguments from the isolated root of the repository, with the six module paths expanded under `.claude/skills/sw-factory/skills/shared/tests/` in table order:

```text
-p no:cacheprovider --tb=short -q .claude/skills/sw-factory/skills/shared/tests/test_redact.py .claude/skills/sw-factory/skills/shared/tests/test_run_manifest.py .claude/skills/sw-factory/skills/shared/tests/test_session_stream.py .claude/skills/sw-factory/skills/shared/tests/test_follow_ups.py .claude/skills/sw-factory/skills/shared/tests/test_learn.py .claude/skills/sw-factory/skills/shared/tests/test_run_check.py --junitxml=/tmp/ef142-review.xml
```

| Temporary local evidence | SHA-256 |
|---|---|
| JUnit XML | `0850ec6f47b6c386e6b84f544c585235779f3901142e1578f68dcec8a26889c0` |
| Launcher and pytest output | `03ac57401383ea57820868243b84882b70a41eb04494ae1c8c2f22640c8506d9` |
| Sorted UTF-8 JUnit classname::name strings, each terminated by LF | `6213f005c2e89b1dfaf3d75279ac2645f4b810a58b1aef02360f91a74c667e33` |

### Disposition after replay

No correction is indicated by these cases. The unchanged run_check module passed its existing synthetic redaction check for log and result. Three workflow tests inspect YAML text. A simulated failed scan withholds the upload marker. These observations do not establish provider cancellation behavior or prove that an independent scanner rejected every outgoing byte.

R08 stays open for independent output evidence, cancellation and ownership reconciliation. Full regression, deterministic evaluations, strict documentation build, rollback drill, hosted CI and authenticated feature acceptance were outside the replay. Keep #142 open pending evidence and integration reconciliation. No downstream work or branch alignment is authorized by these results.

### Owner review of the offline report

The owner reviewed and approved the [offline report at 1a95f3a](https://github.com/FabienMeyer/engineering-factory/blob/1a95f3ab3b3510841e0c50b5b1beb0651d494d1b/docs/baseline/g1-reference-review.md#authorized-offline-replay) in the working conversation. The approval covers the reported results and limitations for the 72 selected tests on eLIMS `a67c8f0f7baaf59d3020611f4f87fc9ad1568251`.

The independent output checks, cancellation coverage and integration reconciliation remain open. This record grants no waiver or further execution authority and does not establish the authenticated feature acceptance required by R13. G1 and #142 remain open.

### Supplementary offline checks for R08

The owner authorized temporary tests only. This evidence is separate from the approved 72-test replay. All 44 staged files matched their Git blobs at eLIMS `a67c8f0f7baaf59d3020611f4f87fc9ad1568251` before and after execution. Python 3.13.5 and pytest 9.2.0 ran offline with network and subprocess creation blocked. A fake transport captured issue bodies before cleanup. The first fixture omitted planning label creation. After correcting the fake transport only, all 24 cases passed in a fresh directory.

Each row ran once per delivery, planning and feature runner. The three workflow definitions require `artifacts_safe=true` even under `always()` and collect the corresponding parent directory.

| Local scenario | Markers observed | Interpretation |
| --- | ---: | --- |
| Normal finalization | 3/3 | Both reads completed |
| Handled error with partial file | 3/3 | Partial output included in cleanup |
| Interrupt before finalization | 0/3 | No eligibility signal |
| Interrupt during first read | 0/3 | Cleanup incomplete |
| Interrupt during second read | 0/3 | Verification incomplete |
| Read denied | 0/3 | Finalizer raised a redaction error |
| Synthetic value restored before second read | 0/3 | Finalizer rejected residual data |
| Interrupt after finalization | 3/3 | Existing marker persisted |

A separate Python reader imported no candidate modules. It rejected a seeded control and accepted benign UTF-8. It checked all 24 captured bodies and 30 files from the nine marked directories, including sibling files, partial output and reassembled JSON stream deltas. No tracked synthetic payload remained. Expected masking and benign accented text were preserved where applicable. Inputs covered three token patterns and an opaque environment value. Unmarked directories were excluded from the clean-output claim.

Temporary evidence fingerprints (SHA-256) identify this run. The private fixtures and logs are excluded from this repository.

| Item | Digest |
| --- | --- |
| Final fixture | `b7f47c290b0738d1c617a5ffb1378ad82474ea41988896794221897840ea43e3` |
| Independent reader | `6c1c3a511165b1bbbd3b45178da4c92dfcf7fe4aca705a78e24c78544b2dc8e6` |
| Final pytest log | `72bfc93242a61518ef3aece8bf9ec5a80fe01f07250484ac5dc380e6c8c4edb5` |

The [GitHub comparison](https://github.com/FabienMeyer/elims/compare/77522f62c591793031af76857e43702f616854c5...a67c8f0f7baaf59d3020611f4f87fc9ad1568251) places main four commits ahead and zero behind integration/141-software-factory-v2-harness. The integration tip is the merge base. Evidence applies to main only. The owner subsequently selected the qualification revision below.

R08, #142 and G1 remain open. Local interrupts model control flow only. No upload, hosted cancellation, post-scan mutation check or authenticated feature acceptance took place. Provider evidence must establish what happens when cancellation follows marker emission. R13 remains separate. Neither eLIMS branch changed during this work.

### Qualification revision for ISSUE-301

The owner confirmed [eLIMS main at a67c8f0f7baaf59d3020611f4f87fc9ad1568251](https://github.com/FabienMeyer/elims/tree/a67c8f0f7baaf59d3020611f4f87fc9ad1568251) in the working conversation. Use this exact commit for #142 qualification. Both the 72-case replay and the 24 supplementary simulations refer to that revision. The integration tip remains a historical comparator. Results do not carry forward automatically to later commits.

This resolves the choice of revision. R08 still needs hosted cancellation evidence. For cancellation before and after marker emission, record the run revision, step outcome, marker state and actual artifact availability. If an artifact exists, verify its contents independently before drawing a safety conclusion. A local marker alone cannot establish whether an upload occurred.

G1 and #142 remain open. R13 still requires authenticated feature acceptance. This decision authorizes no workflow execution, branch changes in eLIMS or ticket closure.

### R13 owner approval and GitHub evidence

The owner explicitly approved R13 in the working conversation following selection of `a67c8f0f7baaf59d3020611f4f87fc9ad1568251` for ISSUE-301. The human decision is recorded. The authenticated feature receipt remains outstanding.

[Leaf #142](https://github.com/FabienMeyer/elims/issues/142) specifies one owner acceptance via `/accept` on the complete feature pull request. [Tracking issue #141](https://github.com/FabienMeyer/elims/issues/141) remains open. A GitHub query across open and closed pull requests returned no PR with head `FabienMeyer:integration/141-software-factory-v2-harness`. The merged leaf PR #170 targeted main directly. Preserve the feature PR link, authenticated owner action and revision binding when available. No command was posted on the owner's behalf.

The read-only recheck found all 18 workflow definitions on eLIMS main individually marked `disabled_manually`, zero queued runs and zero in progress. The six runs on the pinned revision were dependency updates. None supplied hosted cancellation evidence. This snapshot covers individual workflows only. R08 and G1 remain open. No workflow was enabled or dispatched.
