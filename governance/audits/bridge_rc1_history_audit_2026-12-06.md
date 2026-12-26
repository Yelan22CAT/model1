# Bridge RC1 Historical Verification Audit

Date: 2026-12-06  
Repository: `Yelan22CAT/model1`  
Status: **Historical audit / RC2 requalification input — not an RC1 certification**

## Scope

This audit reconstructs what was actually approved, merged, and verified around Bridge RC1. It distinguishes:

- a GitHub merge performed by the repository owner;
- a successful implementation or reproduction workflow;
- a successful governance candidate workflow;
- acceptance into the protected `main` baseline;
- independent human review or third-party certification.

These states are not interchangeable.

## Findings

### 1. Protected-main governance history was self-merged, not independently approved

The current RC1 baseline file on `main` has 37 associated governance pull requests: PRs #24–#61, excluding unrelated PR #37.

For those 37 pull requests:

- author: `Yelan22CAT`;
- merger: `Yelan22CAT`;
- requested reviewers: none;
- submitted GitHub reviews: 0;
- GitHub approvals: 0;
- 36 of 37 were merged within 60 seconds of creation;
- median creation-to-merge interval: 10 seconds.

The active `Protect main` ruleset required a pull request and prevented deletion/non-fast-forward updates, but its pull-request rule required **0 approving reviews**. The ruleset contained no required-status-check rule. There were no bypass actors, but the owner could still merge their own PR because approval count was zero.

Conclusion: the history has process separation through pull requests, but not independent-principal approval.

### 2. Early main governance checks included one real post-merge failure

Only the final four baseline-changing main commits in this sequence emitted the governance workflow on `push`:

| Main PR | Governance run | Result | Meaning |
|---|---:|---|---|
| #58 | #2 | Failed | The newly merged main state failed material-projection verification. |
| #59 | #4 | Passed | The follow-up main state fixed that specific detected mismatch. |
| #60 | #6 | Passed | The then-current execution-step structure matched its baseline. |
| #61 | #8 | Passed | The then-current protected-path trigger coverage matched its baseline. |

The green runs are real for the exact main snapshots they tested. They do not create independent review, and they do not authorize later experimental evidence changes.

### 3. PR #63 passed implementation tests but failed governance after merge

PR #63, `Test: enforce strict RC1 decision-state schema`, was created at 22:18:17 UTC and merged by the owner into `experiment/human-ai-bridge-v0.1` at 22:19:11 UTC on 2026-10-03.

- base: experimental branch, not `main`;
- reviews: 0;
- prototype checks on the PR head: passed;
- public reproduction on the PR head: passed;
- public reproduction after merge into the experimental branch: passed;
- governance verification after the experimental branch changed: **failed**.

The failure was correct: the experimental branch changed protected public-evidence files and the public reproduction workflow, while protected `main` still anchored the earlier evidence identity.

Therefore:

`Implementation/Reproduction Green != Protected Governance Acceptance`

### 4. PR #64 reached a green governance candidate but was never accepted into main

PR #64, `Governance: revalidate protected RC paths after merge`, contains 26 commits and remained:

- open;
- draft;
- unmerged;
- reviews: 0.

Its governance workflow run #29 passed on 2026-10-04.

That candidate materially improved the verifier by fetching the remote experimental evidence files and checking both GitHub metadata blob IDs and content-derived blob IDs against protected anchors. It also proposed a broader post-merge trigger design.

However, PR #64's own audit comment explicitly required it to remain draft pending human review and warned against silently re-anchoring the newer experimental evidence. A green run on this unmerged candidate did not update the protected `main` baseline.

Therefore:

`Candidate Governance Green != Main Baseline Promotion`

### 4a. The green PR #64 verifier still omitted normative-anchor verification

After PR #64's green run, commit `32c50ce2f611eac1505d8e77d065fd01e92f11b3` changed `SPEC_v1.0-rc1.md` on the experimental branch by adding the surface-language contract.

The protected baseline still anchors the earlier SPEC blob:

- protected expected SPEC blob: `b351695d5b7c9435b8dc8e619d5b912ef5a763b0`;
- current experimental SPEC blob: `0aa5cf18c078986d1a16c9b436e4ac5da83e7c09`.

That commit produced:

- Public Reproduction: passed;
- prototype checks: passed;
- Governance Verification run #33: failed.

A 2026-12-06 replay of PR #64's exact verifier (`bridge-rc1-verification-execution-v9`) against the current historical experimental branch returned `"match": true` even while the SPEC blob remained mismatched. Code inspection explains why: the verifier fetched and checked the public workflow and listed public-evidence files, but did not fetch and compare all top-level normative anchors such as SPEC, COMPATIBILITY, and INVARIANTS.

Therefore PR #64 improved evidence-file verification but was still incomplete:

`Exact Evidence Blobs Checked != All Normative Anchors Checked`

RC2 must verify every declared remote normative and evidence anchor by both GitHub blob ID and locally derived content blob ID.

### 5. The latest PR #22 split result is internally consistent

At PR #22 head `846852fcb84554a7fa6c80c7ea52e0d81c9a3533` on 2026-10-20:

- Bridge RC1 Public Reproduction run #95: **passed**;
- Bridge RC1 Governance Verification run #50: **failed**;
- failed step: `Verify evidence execution profile`;
- reason: `public reproduction workflow blob mismatch`;
- run attempt: 1;
- actor and triggering actor: `Yelan22CAT`;
- no successful rerun or override replaced this result.

This is not contradictory. The implementation reproduced its own expected behavior, while the protected governance layer rejected an evidence identity that had not been accepted into `main`.

## Historical status decision

- PR #22 is preserved as an experimental historical record.
- Its red governance run must not be rewritten, suppressed, or cosmetically rerun to imply RC1 acceptance.
- PR #64 is preserved as an unmerged governance candidate, not as an accepted baseline.
- RC1 is **not promoted by this audit**.
- The strict state-schema work remains technically useful input for RC2, but must be requalified from a clean branch based on current `main`.

## RC2 requalification gates

1. Start from the current protected `main`, not from the 394-commit PR #22 history.
2. Import only the minimum intended implementation snapshot.
3. Version RC2 normative files, public-reproduction paths, workflow names, profiles, and digests explicitly.
4. Keep implementation changes and protected baseline acceptance as separate reviewable changes.
5. Verify every exact remote normative and evidence blob, not only filenames, command presence, or a subset of anchors.
6. Ensure any status check intended to be required is always emitted; avoid path-filter liveness deadlocks.
7. Record clearly whether review is owner review, collaborator review, or independent-principal review.
8. Do not claim independent approval when GitHub review count is zero.
9. Run, in order:
   - deterministic local tests;
   - public reproduction;
   - adversarial state-schema regression;
   - exact evidence-identity verification;
   - protected governance verification;
   - post-merge canonical-main verification.
10. Keep RC2 in `Candidate / Verification Pending` until every applicable gate is evidenced.

## Evidence links

- PR #22: https://github.com/Yelan22CAT/model1/pull/22
- PR #24: https://github.com/Yelan22CAT/model1/pull/24
- PR #63: https://github.com/Yelan22CAT/model1/pull/63
- PR #64: https://github.com/Yelan22CAT/model1/pull/64
- Latest failed governance run: https://github.com/Yelan22CAT/model1/actions/runs/39435344727
- Latest successful public reproduction: https://github.com/Yelan22CAT/model1/actions/runs/39435344722
- Green unmerged governance candidate: https://github.com/Yelan22CAT/model1/actions/runs/37169299204
- Main ruleset: https://github.com/Yelan22CAT/model1/rules/17630488
