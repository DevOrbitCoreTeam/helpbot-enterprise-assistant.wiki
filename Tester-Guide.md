# Tester Guide

## Test environment

For frontend integration testing, start all three services using [[Developer Guide]]:

- ERP backend: `http://127.0.0.1:8100`
- HelpBot: `http://127.0.0.1:8200`
- CampusDesk: `http://127.0.0.1:5173`

Test the developer's pull-request branch. Confirm the branch name and latest commit before testing so the result is tied to the code actually under review.

The ERP backend uses a local SQLite database and `scripts/run_erp.py` runs migrations and seeding during startup. The database path defaults to `campusdesk-demo/backend/data/campusdesk_erp.db`. Do not run seed/startup commands against data that must be preserved.

## QA workflow in a pull request

### First testing round

1. Wait for the developer's explicit “ready for testing” comment in the PR.
2. Confirm the PR branch and latest commit.
3. Review the issue description and acceptance criteria.
4. Execute relevant functional, negative, permission, and regression tests.
5. If an issue or observation is found, add a comment to the same PR. Include reproduction steps, expected result, actual result, impact, and a screenshot/recording when useful.
6. Retest after the developer pushes a fix. Check that the fix is present in the latest commit.
7. Repeat until all findings are resolved and the tester can provide an explicit green signal.

### After code review changes

If the reviewer requests code changes after the first QA green signal:

1. Wait for the developer to push the review changes to the same PR branch.
2. Test the updated commit, focusing on the changed code and affected regression areas.
3. If a defect is found, report it in the same PR and repeat the fix/retest loop.
4. If verification passes, add an explicit QA approval comment to the PR. A screenshot is not required for this approval-only comment.

If the reviewer approves without requesting code changes, a second QA round is not required by the stated workflow.

### QA approval comment

The approval comment should clearly state that the tester checked the latest PR branch/commit, identify the scope tested, and record the result. Do not approve based only on the developer's description or an earlier commit.

Example:

```text
QA Approval

Tested branch: <branch-name>
Commit: <short-commit-sha>
Scope: <issue / acceptance criteria / regression areas>
Result: Passed
Open blocking issues: None
```

## Seeded test accounts and data

The ERP seed script creates HOD, professor, and student demo users. Default local demo credentials are documented in the repository README; use them only in a local test environment. The seed script supports `SEED_HOD_PASSWORD`, `SEED_PROF_PASSWORD`, and `SEED_STUDENT_PASSWORD` overrides.

| Role | Username | Default local password |
|---|---|---|
| HOD | `hod.admin` | `HodPass@2026` |
| Professor | `prof.navarro` | `ProfPass@2026` |
| Student | `stu.mayachen` | `StudentPass@2026` |

Seed data includes courses, a course activity, a sample library PDF, fee assignments, and an online examination. HelpBot tests use temporary databases and fixtures under `helpbot-service/tests/fixtures/`.

## Automated tests

Run commands from the indicated directory.

| Suite | Command | Notes |
|---|---|---|
| CampusDesk frontend | `npm test` from `campusdesk-demo/` | Runs `node --test tests/*.test.mjs`. |
| CampusDesk frontend build | `npm run build` from `campusdesk-demo/` | Included in release build workflow. |
| CampusDesk backend E2E | `python tests/test_erp_e2e.py` from `campusdesk-demo/backend/` | Uses a temporary DB. The README notes a HelpBot import conflict in the final check; this script is not run by release CI. |
| HelpBot backend | `pytest -v` from `helpbot-service/` | Run inside the HelpBot Python environment. |
| Focused HelpBot codebase tests | `python -m pytest -v tests/test_codebase_intelligence.py` from `helpbot-service/` | Tests optional GitHub codebase indexing behavior. |
| HelpBot widget launcher | **[TODO: verify]** | `helpbot-service/tests/test_widget_launcher_visibility.mjs` exists, but no repository npm script or CI invocation was verified for it. |

The release workflow runs frontend install/build/tests, CampusDesk Python source compilation, and HelpBot pytest after a PR is merged into `release-candidate`. It does not run the CampusDesk backend E2E script.

## Manual and regression matrix

| Area | Checks |
|---|---|
| Login and page isolation | Confirm unauthenticated users remain on/login to the login page; verify invalid credentials fail; check HOD, professor, and student see only permitted actions and routes. |
| Session expiry and 401 | Log in, expire/revoke the session, then make an authenticated request. Confirm the token is cleared and the user is redirected to `/login`; confirm the login request itself is not treated as an expired session. |
| Widget mount/unmount | Confirm HelpBot mounts only after authentication. Log out and confirm `<helpbot-assistant>` and the host adapter are removed. Check graceful behavior when HelpBot is offline or widget config/script loading fails. |
| Live DOM/page context | Navigate between routes while logged in. Confirm the widget receives updated safe context (`tenant_id`, `application_id`, `user_id`, `role`, `module_id`, `screen_id`, `route`, `page_title`, `locale`) and no password, payment data, or raw HTML is included. |
| Chat isolation | Verify one user cannot read/delete another user's conversation; verify tenant data is not returned across tenants. |
| Walkthroughs and documents | Exercise document upload, grounded answers, source metadata, and no-evidence response. Test available fixture formats and walkthrough transcript fixtures (`.vtt`/`.srt`). |
| ERP profile workflow | Student/professor edit, submit, lock, rejection, correction/resubmit, approval, and reopen paths. |
| Courses and activities | Create/publish course and activity, register as student, submit answers, verify progress, and grade as professor. |
| Library | Verify valid PDF upload/read/download, invalid PDF rejection, and student upload denial. |
| Fees and payments | Verify fee assignment, payment success/failure simulation, balance update, and receipt behavior. |
| Exams | Verify exam creation/publishing, student start/save/submit/lock, objective grading, professor short-answer evaluation, and result release. |
| Voice / TTS / STT | Not implemented in baseline. Do not expect microphone or speech controls; see `docs/feature-roadmap.md`. |
| Video / image / semantic retrieval | Not implemented in baseline; see `docs/feature-roadmap.md`. |

The matrix reflects documented features and existing tests. Detailed per-role acceptance cases beyond these flows are **[TODO: verify]** with the product owner.

## Bug report comment template

```text
QA Finding

Title:
Environment:
PR branch:
Commit tested:
Role/account used (never include a real password or token):
Preconditions and test data:
Steps to reproduce:
Expected:
Actual:
Frequency:
Impact / severity:
Screenshot / recording:
Regression? (last known good version):
```

Remove tokens, passwords, and personal data from logs and screenshots.

## QA sign-off expectations

QA approval must be explicit and recorded in the PR. The approval should identify the tested branch/commit, scope, result, and any accepted non-blocking limitations. Keep defect reports, developer fixes, retest results, and final approval in the same PR conversation.

The exact GitHub review permission model and whether QA approval is enforced by branch protection are **[TODO: verify]** with maintainers.
