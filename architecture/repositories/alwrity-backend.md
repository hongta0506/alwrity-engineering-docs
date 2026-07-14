# ALwrity Backend Repository Profile

Source profile: 2026-07-14. Evidence: tracked `main@4494b2d2`. Live runtime is not implied.

## Responsibility

FastAPI Python backend owning all API routes, business logic services, database models, LLM provider integrations, external platform integrations, and backend image publication.

## Canonical sources

- Entry point: `backend/main.py`, `backend/app.py`
- Dependencies: `backend/requirements.txt`
- Docker: `backend/Dockerfile`, `docker-compose.yml`
- Database: `backend/database.py`, `backend/models/`
- Config: `backend/.env.example`, `backend/config/`
- Routes: `backend/routers/`, `backend/api/`
- Services: `backend/services/`
- Tests: `backend/test/`
- Utilities: `backend/alwrity_utils/`

## Technology stack

| Layer | Technology |
|---|---|
| Language | Python 3.11 |
| Framework | FastAPI |
| ASGI Server | Uvicorn (dev) / Gunicorn (prod) |
| ORM | SQLAlchemy |
| Database | PostgreSQL 15 (prod) / SQLite (dev) |
| Auth | Clerk JWT |
| LLM | Gemini, HuggingFace, OpenAI |
| Task Queue | APScheduler |
| Caching | Redis |

## Release profile

- Dev: `uvicorn main:app --reload` (local)
- Production: `gunicorn -c gunicorn_config.py main:app` (Docker)
- Image: `backend/Dockerfile` → `python:3.11-slim` base

## Route organization (3 tiers)

1. **Inline routes** in `main.py` — health checks, rate limiting, SEO dashboard (25+ endpoints)
2. **Routers** (`backend/routers/`) — FastAPI `APIRouter` modules, feature-flag aware
3. **API modules** (`backend/api/`) — Legacy monolithic API files

## Known gaps

- No automated test CI workflow.
- No lint/format enforcement.
- Legacy API modules (`backend/api/`) coexist with router pattern — migration incomplete.
- 7 test files total — minimal coverage.
- Raw SQL migrations without framework (no Alembic).

## Safe-change checklist

1. Classify service-local versus shared change.
2. Verify affected routes and database models.
3. Run `pytest` before merging.
4. Check backward compatibility of DB migrations.
5. Update docs when API contracts change.
