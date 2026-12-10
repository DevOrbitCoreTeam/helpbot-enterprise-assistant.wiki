# HelpBot Enterprise Assistant

This repository contains CampusDesk, a role-based academic ERP demo, and HelpBot, a standalone AI support service with an embeddable web component. The services run independently; the ERP remains usable if HelpBot is offline.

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

## Release-candidate branch

The checked-out branch is `release-candidate`. The repository workflow `Release Candidate Build` runs when a pull request targeting this branch is closed as merged. It compiles CampusDesk backend sources, runs HelpBot pytest tests, and builds/tests the frontend. The ERP E2E script is not run by that workflow because its HelpBot check currently encounters an `app.providers` import conflict.

The repository does not establish branch protection, required reviews, or merge strategy in the inspected files: **[TODO: verify]** with repository settings/maintainers. See [[Release Candidate Checklist]] before promotion.

## More information

- [[Developer Guide]]
- [[Development Guidelines]]
- [[Tester Guide]]
- [[Release Candidate Checklist]]

Repository references: `README.md`, `.github/workflows/release-candidate-build.yml`, `helpbot-service/README.md`.