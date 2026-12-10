# Release Candidate Checklist

Use this checklist for each pull request targeting `release-candidate` and for sprint-end promotion. The required order is: development → first QA green signal → code review → any review-fix retest → merge.

## Developer — before requesting QA

- [ ] Confirm the GitHub Issue was prioritized in sprint planning and assigned.
- [ ] Create the feature/fix branch from the latest `release-candidate`.
- [ ] Keep the change scoped to the issue and acceptance criteria.
- [ ] Add the PR targeting `release-candidate` and link the GitHub Issue.
- [ ] Review the full diff and remove unrelated edits.
- [ ] Keep local environment files, tokens, credentials, and database files out of the change.
- [ ] Run targeted tests for changed behavior.
- [ ] Run applicable repository checks:
  - [ ] `npm ci --legacy-peer-deps`, `npm run build`, and `npm test` from `campusdesk-demo/`.
  - [ ] `python -m compileall -q app scripts` from `campusdesk-demo/backend/`.
  - [ ] `python -m pytest -v` from `helpbot-service/`.
- [ ] Confirm any required data migration is reviewed and safe.
- [ ] When the implementation is ready, add a comment in the PR requesting tester verification and identify the commit/branch to test.

## Tester — first QA round

- [ ] Test the PR branch and confirm the latest commit.
- [ ] Verify the issue acceptance criteria and relevant manual regression rows in [[Tester Guide]].
- [ ] Verify affected login, role isolation, session, widget lifecycle, context, and user/tenant chat-isolation behavior where relevant.
- [ ] Verify affected ERP workflows and HelpBot behavior, including offline/mock mode where relevant.
- [ ] Record every defect or observation in the same PR with reproduction steps and expected/actual results.
- [ ] Attach screenshots/recordings when they help demonstrate a finding.
- [ ] Retest developer fixes on the updated branch/commit.
- [ ] Repeat the fix/retest cycle until all blocking findings are resolved.
- [ ] Add an explicit QA green-signal comment before code review begins.

## Reviewer — code review

- [ ] Review the implementation after the first QA green signal.
- [ ] Check correctness, maintainability, security, tests, and scope.
- [ ] If acceptable, approve the PR and leave an approval comment.
- [ ] If changes are required, leave actionable comments with reasons.
- [ ] Confirm requested changes are addressed before approval.

## Tester — second QA round, when review changes were requested

- [ ] Test the updated PR branch/commit after the developer pushes review changes.
- [ ] Focus on the changed areas and relevant regressions.
- [ ] Report any new issue in the same PR and repeat the fix/retest loop.
- [ ] If verification passes, add an explicit QA approval comment. A screenshot is not required for an approval-only comment.
- [ ] If the reviewer requested no changes, the initial QA green signal remains valid; a second QA round is not required by the stated workflow.

## Merge into `release-candidate`

- [ ] QA green signal is recorded.
- [ ] Reviewer approval is recorded.
- [ ] If review changes were requested, the second QA approval is recorded.
- [ ] Required review conversations are resolved.
- [ ] Applicable automated checks have passed.
- [ ] No unresolved blocking issue remains.
- [ ] Merge the developer branch into `release-candidate` using the repository's approved merge process.

The release build workflow is documented as running after a pull request targeting `release-candidate` is merged. Review the workflow result after merge; it is not a pre-merge QA substitute. Do not report the CampusDesk E2E script as CI-passed because the current workflow does not run it.

## Sprint-end promotion: `release-candidate` → `develop`

- [ ] Review the sprint's merged issues and outstanding defects.
- [ ] Confirm the sprint scope is integrated in `release-candidate`.
- [ ] Confirm applicable QA, code-review, and CI results.
- [ ] Review release notes and known issues.
- [ ] Obtain the team's release/promotion decision.
- [ ] Merge `release-candidate` into `develop` using the approved process.

## Stable promotion: `develop` → `master`

- [ ] Confirm the main issues targeted for the release are resolved or explicitly accepted by the authorized owner.
- [ ] Confirm the team considers `develop` ready for stable promotion.
- [ ] Confirm QA, review, CI, release notes, and known-issue status.
- [ ] Obtain release-owner approval.
- [ ] Merge `develop` into `master` using the approved process.

## Repository and process items to verify

- [ ] Confirm branch protection, required approvals, merge permissions, and promotion authority with maintainers: **[TODO: verify]**.
- [ ] Confirm the exact release criteria for “main issues resolved”: **[TODO: verify]**.
- [ ] Confirm whether additional architecture/security sign-offs are required: **[TODO: verify]**.
- [ ] Confirm HelpBot `.env.example` values and comments against `helpbot-service/backend/app/core/config.py`: **[TODO: verify]**.
- [ ] Confirm invocation/CI coverage for `helpbot-service/tests/test_widget_launcher_visibility.mjs`: **[TODO: verify]**.

## Baseline limitations

Voice, image, video-card, and semantic-retrieval capabilities are documented as not implemented in the baseline; see `docs/feature-roadmap.md`. Do not make release acceptance depend on these features unless the relevant issue explicitly adds them.
