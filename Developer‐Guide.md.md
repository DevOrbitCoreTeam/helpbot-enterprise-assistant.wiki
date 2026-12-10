# Developer Guide

## Prerequisites

- Python 3.10+ is listed by the root README; HelpBot's `pyproject.toml` requires Python 3.11+.
- Node.js 18+ and npm for the frontend; CI currently uses Node.js 22.
- Git.
- A Gemini API key only for live Gemini responses. HelpBot supports mock mode for offline work.
- No Docker setup is documented: **[TODO: verify]** if a container workflow is introduced.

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