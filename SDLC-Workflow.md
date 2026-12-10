## Overview

This page describes the team's Software Development Life Cycle (SDLC), from raising a GitHub Issue through development, testing, code review, and release promotion.

The workflow uses GitHub Issues and Pull Requests (PRs) to track implementation, QA findings, fixes, review decisions, and approvals.

## SDLC flowchart

<!-- Add or embed the SDLC flowchart below this heading. -->

_Add the workflow diagram here._

## Workflow stages

### 1. Issue creation and sprint planning

1. A new work item is raised in GitHub Issues.
2. The team discusses, prioritizes, and schedules the issue during sprint planning.
3. The issue is assigned to a developer.
4. The developer reviews the issue, scope, expected behavior, and acceptance criteria before starting work.

### 2. Branch creation and development

1. The developer creates a feature or fix branch from `release-candidate`.
2. The developer implements the assigned issue on that branch.
3. The developer runs relevant local tests and checks.
4. The developer keeps the change focused on the issue and avoids unrelated modifications.

### 3. Pull request creation

1. The developer opens a PR from the working branch into `release-candidate`.
2. The PR references the related GitHub Issue.
3. The PR description summarizes the change, acceptance criteria, and validation performed.
4. When the implementation is ready for QA, the developer adds a comment in the same PR explicitly requesting the tester to test the branch.

### 4. First QA cycle — test, report, fix, and retest

1. The tester checks out or otherwise tests the PR branch and confirms the latest commit.
2. The tester verifies the issue's acceptance criteria and relevant regression scenarios.
3. If a defect or observation is found, the tester adds a comment to the same PR. The comment should include reproduction steps, expected behavior, actual behavior, and a screenshot or recording where useful.
4. The developer investigates the finding, makes the required correction, and pushes the changes to the same branch.
5. The tester tests the updated branch and records the result in the same PR.
6. Repeat this test → report → fix → retest cycle until the tester gives an explicit green signal.

Do not treat silence or a developer's statement that a fix is complete as QA approval.

### 5. Code review

1. After the first QA green signal, the developer requests a code review.
2. The reviewer independently examines correctness, maintainability, security, tests, and scope.
3. If the implementation is acceptable, the reviewer approves the PR and leaves an approval comment.
4. If changes are required, the reviewer adds actionable comments explaining what needs to be changed and why.
5. The developer addresses the review comments and pushes the updates to the same branch.

### 6. Second QA verification — when review changes were requested

1. After the developer pushes changes requested by the reviewer, the tester performs a second verification round on the updated branch.
2. The tester focuses on the changed areas and relevant regression scenarios.
3. If another issue is found, the tester reports it in the same PR and the test/fix/retest cycle continues.
4. If verification passes, the tester adds an explicit QA approval comment to the PR.

A screenshot is not required for an approval-only comment. Screenshots should be included when reporting defects or when they help explain a finding.

If the reviewer approves without requesting code changes, the initial QA green signal remains valid; a second QA round is not required by this workflow.

### 7. Merge into `release-candidate`

The developer branch can be merged into `release-candidate` when:

- The required QA green signal is recorded.
- The code reviewer has approved the PR.
- If review changes were requested, the second QA approval is recorded.
- Required review conversations are resolved.
- Applicable automated checks have passed.
- No unresolved blocking issue remains.

Follow the repository's configured merge and approval rules. Do not bypass branch protection or required checks.

### 8. Sprint-end promotion — `release-candidate` to `develop`

After a sprint:

1. The team reviews the work merged into `release-candidate`.
2. The team checks outstanding issues, defects, QA results, and CI status.
3. Once the sprint's integration is considered ready, `release-candidate` is merged into `develop`.

### 9. Stable release promotion — `develop` to `master`

1. The team reviews the main issues targeted for the release.
2. Confirm that the main issues are resolved or explicitly accepted by the authorized owner.
3. Confirm that required testing, code reviews, CI checks, and release notes are complete.
4. Once the team considers the release ready, `develop` is merged into `master`.

The release owner and maintainers should confirm the final promotion decision and repository permissions.

## Roles and responsibilities

| Role | Responsibilities |
|---|---|
| Issue owner / Product Owner | Raises or clarifies the issue, defines expected behavior and acceptance criteria, and participates in sprint prioritization. |
| Developer | Creates the branch, implements the issue, opens the PR, requests testing, fixes QA findings, and addresses review comments. |
| Tester / QA | Tests the PR branch, records defects and evidence, retests fixes, and provides explicit QA approval. |
| Code reviewer | Independently reviews the implementation and either approves it or requests changes with reasons. |
| Team / release owner | Coordinates sprint-end integration and decides when the branches are ready for promotion. |

## Pull request communication rules

Keep the full development and QA history in the same PR:

- Developer: comment when the branch is ready for testing.
- Tester: report each defect or observation with clear reproduction details and supporting evidence where useful.
- Developer: push fixes to the same branch.
- Tester: record retest results and the first QA green signal.
- Reviewer: approve with a comment or request changes with reasons.
- Developer: push review updates to the same branch.
- Tester: record second QA approval when review changes require re-verification.

## Branch flow summary

```text
GitHub Issue
    |
    v
Sprint Planning and Assignment
    |
    v
Developer Branch (created from release-candidate)
    |
    v
Pull Request -> release-candidate
    |
    v
First QA: Test -> Findings -> Fix -> Retest
    |
    v
QA Green Signal
    |
    v
Code Review
    |
    +---- Changes requested
    |          |
    |          v
    |     Developer fixes and pushes
    |          |
    |          v
    |     Second QA verification
    |          |
    |          v
    |     QA approval
    |
    v
PR approved and required checks pass
    |
    v
Merge into release-candidate
    |
    v
Sprint end: release-candidate -> develop
    |
    v
Main release issues resolved and release approved
    |
    v
develop -> master
```

## Related Wiki pages

- [[Developer Guide]]
- [[Development Guidelines]]
- [[Tester Guide]]
- [[Release Candidate Checklist]]
