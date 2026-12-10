# HelpBot Enterprise Assistant

This repository contains CampusDesk, a role-based academic ERP demo, and HelpBot, a standalone AI support service with an embeddable web component. The services run independently; CampusDesk remains usable if HelpBot is offline.

## Architecture and local ports

| Component | Directory | Local port | Technology and responsibility |
|---|---|---:|---|
| CampusDesk frontend | `campusdesk-demo/` | 5173 | Vue 3, Vue Router 4, Vite; role-based SPA |
| CampusDesk backend | `campusdesk-demo/backend/` | 8100 | FastAPI; SQLite, migrations, bearer sessions, RBAC |
| HelpBot service | `helpbot-service/` | 8200 | FastAPI; knowledge ingestion, retrieval, AI provider, conversations |
| HelpBot widget | `helpbot-service/widget/` | Served by HelpBot | Browser Web Component, `<helpbot-assistant>`, isolated with Shadow DOM |

The widget is not a separate service or npm package. HelpBot serves its script at `/widget/src/helpbot-widget.js`. CampusDesk loads the widget after authentication and supplies sanitized page context.

## Technology

- Python / FastAPI for both backends; SQLite for local persistence.
- Vue 3, Vue Router, and Vite for the CampusDesk frontend.
- Native JavaScript Web Component for the widget.
- Gemini provider for live AI; HelpBot also has a deterministic mock provider for offline testing.
- Pytest for HelpBot backend tests; Node's test runner for frontend tests; a Python E2E script for CampusDesk.

## Branches and release flow

The team's intended branch flow is:

1. Developers create feature/fix branches from `release-candidate`.
2. Each developer opens a pull request from their branch into `release-candidate`.
3. After the implementation is ready, the developer requests testing in the same pull request.
4. The tester records observations and evidence in PR comments. The developer fixes the findings and pushes updates to the same branch; testing repeats until the tester gives a green signal.
5. A reviewer then reviews the code. If changes are requested, the developer updates the same branch; the tester performs a second verification round and records approval.
6. Once testing and code review are approved, the developer branch is merged into `release-candidate`.
7. At sprint end, `release-candidate` is merged into `develop`. When the main issues are resolved and the release is considered ready, `develop` is merged into `master`.

See [[Development Guidelines]], [[Tester Guide]], and [[Release Candidate Checklist]] for the detailed responsibilities and gates.

The checked-out branch and repository workflow may vary by checkout. The repository workflow `Release Candidate Build` is documented as running when a pull request targeting `release-candidate` is closed as merged. Confirm current workflow configuration and branch settings before relying on it. Branch protection, required approvals, merge strategy, and who is authorized to promote branches are **[TODO: verify]** with repository maintainers.

## More information

- [[Developer Guide]]
- [[Development Guidelines]]
- [[Tester Guide]]
- [[Release Candidate Checklist]]

Repository references: `README.md`, `.github/workflows/release-candidate-build.yml`, `helpbot-service/README.md`.
