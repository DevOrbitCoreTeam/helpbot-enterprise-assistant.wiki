# Development Guidelines

## Engineering principles

- **KISS:** choose the simplest viable design.
- **SOLID:** apply principles where they improve maintainability; avoid adding structure without a concrete need.
- **DRY:** share genuinely repeated behavior, but do not build a generic framework for one use.
- **YAGNI:** do not implement speculative capabilities.
- Prefer explicit, human-readable code that is easy to debug over clever one-liners or unnecessary abstractions.
- Make the smallest reasonable change within the issue scope. Avoid unrelated refactoring, wrappers, and unnecessary abstractions.
- Review the complete diff before finishing. Keep secrets, local machine paths, and local data files out of commits.

## Team SDLC workflow

The following is the team's stated development and release process. Follow the sequence and keep issue, QA, and review discussion traceable.

### 1. Issue creation and sprint planning

1. A work item is raised in GitHub Issues.
2. The team discusses and prioritizes the issue during sprint planning.
3. The issue is assigned to a developer.
4. The developer confirms the issue scope, expected behavior, and acceptance criteria before implementation.

### 2. Development and pull request

1. The developer creates a feature/fix branch from `release-candidate`.
2. The developer implements the issue on that branch and runs relevant local tests.
3. The developer opens a pull request from the working branch into `release-candidate`.
4. The PR should reference the GitHub Issue and summarize the implementation, test evidence, and any known limitations.
5. When the implementation is ready for testing, the developer adds a comment in the same PR explicitly requesting the tester to test the branch.

### 3. First QA cycle — test/fix/retest loop

1. The tester checks out or otherwise tests the PR branch, not an unrelated local branch.
2. If the tester finds a defect or observation, the tester adds a comment to the same PR with:
   - clear reproduction steps;
   - expected and actual behavior;
   - relevant impact;
   - screenshot or recording where it helps demonstrate the issue.
3. The developer investigates, fixes the finding, and pushes the changes to the same branch.
4. The tester retests the updated branch and records the result in the same PR.
5. Repeat the test → finding → fix → retest cycle until the tester gives an explicit green signal.

Do not treat silence, an unresolved conversation, or a developer's statement that a fix is complete as QA approval.

### 4. Code review

1. After the tester gives the first green signal, the developer requests review from the designated reviewer.
2. The reviewer independently examines the implementation, correctness, maintainability, security, tests, and scope.
3. If the code is acceptable, the reviewer approves the PR and leaves a review comment summarizing the approval.
4. If changes are required, the reviewer leaves actionable comments explaining what must be changed and why.
5. The developer addresses the review comments and pushes the updates to the same branch. The developer should reply to or resolve the relevant review conversations according to repository practice.

### 5. Second QA verification after review changes

If the reviewer requested code changes:

1. The tester performs a second verification round on the updated branch, focusing on the changed areas and relevant regressions.
2. The tester records an explicit approval comment in the same PR when verification passes.
3. A screenshot is not required for this approval-only comment. Screenshots should still be attached when reporting a defect or when evidence is otherwise useful.
4. If the tester finds another issue, return to the test/fix/retest loop and do not merge until the tester gives approval again.

If the reviewer requested no changes, the initial QA green signal remains the QA result for the unchanged implementation.

### 6. Merge into release-candidate

Merge the developer branch into `release-candidate` only when:

- the tester's required green signal is recorded;
- the reviewer has approved the code;
- required review conversations are resolved;
- applicable automated checks have passed;
- no unresolved blocking issue remains.

The repository's exact merge permissions and branch-protection settings are **[TODO: verify]** with maintainers. Do not bypass configured controls.

### 7. Sprint-end and release promotion

1. At the end of a sprint, the team reviews the sprint's merged work and readiness.
2. `release-candidate` is merged into `develop` after the sprint.
3. When the main issues are resolved and the team considers the product ready for the next stable release, `develop` is merged into `master`.
4. The team should verify the target branch, release notes, test evidence, and CI status before each promotion.

The exact release authority, approval requirements, merge strategy, and meaning of “main issues resolved” should be confirmed with maintainers/product ownership: **[TODO: verify]**.

## Tests and quality expectations

Add targeted tests for changed behavior and important edge cases. Tests should demonstrate behavior, not redundantly test every line or trivial accessor. Run the smallest relevant test set, then the broader checks required by the change.

Use repository commands from [[Tester Guide]]. Do not claim a suite passed if it was not run. The release workflow does not currently run the CampusDesk E2E script; see [[Release Candidate Checklist]].

## Roles and responsibilities

| Role | Responsibility |
|---|---|
| Issue owner / Product Owner | Clarifies the user outcome, scope, priority, and acceptance criteria; participates in sprint planning. |
| Developer | Implements the assigned issue on a branch from `release-candidate`, opens the PR, requests QA, fixes findings, and responds to review comments. |
| Tester / QA | Tests the PR branch, records defects and evidence in the PR, retests fixes, and provides explicit QA approval. |
| Code reviewer | Independently reviews the code, approves it with a comment, or requests changes with reasons. |
| Team / release owner | Coordinates sprint-end promotion from `release-candidate` to `develop`, and from `develop` to `master` when release criteria are met. |

The repository's `.codex/team/standards.md`, `.codex/team/orchestrator.md`, and `.codex/config.toml` were not present in the inspected workspace. Any additional role names, mandatory independent architect sign-off, or orchestrator-specific process are **[TODO: verify]**; they are not stated as mandatory gates in the SDLC supplied here.

## Final report format

Use a concise, evidence-based report when closing an issue or reporting completion:

- **Outcome:** what changed and the user-visible result.
- **Issue / PR:** links to the GitHub Issue and pull request.
- **Files:** paths changed.
- **Validation:** exact commands run and pass/fail results.
- **QA:** tester, branch/commit tested, cases covered, findings, retest status, and explicit approval.
- **Code review:** reviewer, approval or requested changes, and resolution status.
- **Known gaps:** remaining limitations or `[TODO: verify]` items.
