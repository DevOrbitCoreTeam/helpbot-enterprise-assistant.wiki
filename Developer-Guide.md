# Developer Guide

## Prerequisites

- Python 3.10+ is listed by the root README; HelpBot's `pyproject.toml` requires Python 3.11+.
- Node.js 18+ and npm for the frontend; CI currently uses Node.js 22.
- Git.
- A Gemini API key only for live Gemini responses. HelpBot supports mock mode for offline work.
- No Docker setup is documented in the inspected material: **[TODO: verify]** whether a supported container workflow exists.

## Start the services (Linux/macOS)

Use a separate terminal per service. Commands below follow the repository README. The ERP launcher also runs migrations and seeds demo records when it starts.

### 1. CampusDesk backend — port 8100

```bash
cd campusdesk-demo/backend
python3 -m venv .venv
source .venv/bin/activate
cp .env.example .env
pip install -r requirements.txt
python3 scripts/seed_erp.py
python3 scripts/run_erp.py
```

The seed command is optional before starting: `scripts/run_erp.py` also invokes the seed routine. Seed data is written to the configured local SQLite database and uploads directory; do not point this setup at data you need to preserve.

### 2. HelpBot service — port 8200

```bash
cd helpbot-service
python3 -m venv .venv
source .venv/bin/activate
cp .env.example .env
pip install -r requirements.txt
python3 scripts/run_dev.py
```

For offline testing, set `HELPBOT_AI_PROVIDER=mock` in the local `.env`. For live Gemini responses, set `HELPBOT_GEMINI_API_KEY` locally. Never commit real keys.

The HelpBot `.env.example` could not be inspected when this guide was prepared: **[TODO: verify]** its complete values and comments against `helpbot-service/backend/app/core/config.py`.

### 3. CampusDesk frontend — port 5173

```bash
cd campusdesk-demo
cp .env.example .env.local
npm install
npm run dev
```

Open `http://127.0.0.1:5173/`. For a CI-equivalent dependency install, use `npm ci --legacy-peer-deps`; the repository README explains this flag is needed for the committed Vite/Vue-plugin peer range.

The widget is part of the HelpBot service, not a separately started frontend. With HelpBot running, CampusDesk fetches its widget configuration and loads the script when a user is authenticated.

## Environment variables

Keep local `.env` files out of source control. The names below are verified from the repository's config code and frontend integration.

| Component | Variables |
|---|---|
| CampusDesk backend | `ERP_ENV`, `ERP_HOST`, `ERP_PORT`, `ERP_DATABASE_PATH`, `ERP_LIBRARY_UPLOADS_DIR`, `ERP_CORS_ORIGINS`, `ERP_SECRET_KEY`, `ERP_TOKEN_TTL_HOURS`, `ERP_MAX_PDF_MB` |
| Seeded ERP accounts | `SEED_HOD_PASSWORD`, `SEED_PROF_PASSWORD`, `SEED_STUDENT_PASSWORD` |
| Frontend | `VITE_ERP_API_URL`, `VITE_TENANT_ID`, `VITE_APPLICATION_ID`, `VITE_HELPBOT_API_URL` |
| HelpBot | `HELPBOT_ENV`, `HELPBOT_HOST`, `HELPBOT_PORT`, `HELPBOT_PUBLIC_BASE_URL`, `HELPBOT_CORS_ORIGINS`, `HELPBOT_DATABASE_URL`, `HELPBOT_DATA_DIR`, `HELPBOT_MAX_UPLOAD_MB`, `HELPBOT_CHAT_RATE_LIMIT_PER_MIN`, `HELPBOT_UPLOAD_RATE_LIMIT_PER_MIN`, `HELPBOT_AI_PROVIDER`, `HELPBOT_GEMINI_API_KEY`, `HELPBOT_GEMINI_MODEL`, `HELPBOT_ALLOW_DEV_IDENTITY`, `HELPBOT_WIDGET_TITLE`, `HELPBOT_WIDGET_ACCENT_COLOR` |
| Optional HelpBot codebase indexing | `GITHUB_OWNER`, `GITHUB_REPO`, `GITHUB_BRANCH`, `GITHUB_TOKEN`, `CODEBASE_SYNC_ENABLED`, `CODEBASE_INDEX_PATH`, `CODEBASE_WEBHOOK_SECRET`, `CODEBASE_EMBEDDINGS_ENABLED`, `CODEBASE_EMBEDDING_MODEL` |

For codebase indexing, use a read-only token where possible, keep it in `.env`, and do not expose the development identity adapter to an untrusted network. Verify optional setting defaults in the HelpBot `.env.example`: **[TODO: verify]**.

## Local checks and debugging

- CampusDesk: `http://127.0.0.1:5173/`; its backend defaults to `http://127.0.0.1:8100`.
- HelpBot health: `http://127.0.0.1:8200/api/health`.
- HelpBot AI readiness: `http://127.0.0.1:8200/api/ai/status`.
- HelpBot widget configuration: `http://127.0.0.1:8200/api/widget-config`.
- HelpBot widget script: `http://127.0.0.1:8200/widget/src/helpbot-widget.js`.

If CampusDesk reports HelpBot offline, confirm port 8200 is listening and `VITE_HELPBOT_API_URL` points to the local service. If login fails, ensure the ERP backend is seeded. If you see an address-in-use error, resolve the conflicting process before restarting.

## Git and pull-request workflow

Follow the team's SDLC flow in [[Development Guidelines]]:

1. Pick up an issue that has been prioritized and assigned during sprint planning.
2. Create a focused branch from `release-candidate`.
3. Implement the change and run relevant local checks.
4. Open a pull request targeting `release-candidate`.
5. When the branch is ready for QA, add a comment in the PR explicitly requesting tester verification.
6. Keep all QA observations, fixes, retests, and approvals in that same PR thread. Do not create a replacement PR for normal review fixes.
7. After QA gives the required green signal, request code review.
8. Address review comments on the same branch. If review changes affect behavior, coordinate the required tester retest before merge.
9. Merge only after the required QA and code-review approvals are recorded.

Branch naming conventions, merge permissions, required review counts, and branch-protection settings are **[TODO: verify]** with maintainers. Do not bypass repository controls.

## Setup pitfalls

- Copy each `.env.example` from its own service directory; the frontend uses `.env.local`.
- Do not run `npm audit fix --force`; the root README warns it can create a Vite/plugin incompatibility.
- HelpBot can run without a Gemini key in mock mode.
- The ERP launcher seeds the configured local database on startup. Confirm the configured database path before running it.
