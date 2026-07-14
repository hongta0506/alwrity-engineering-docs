# Local Development Architecture

Verified from local repository state on 2026-07-14. Current Compose, Dockerfiles, and env files override this guide.

## Repository structure

```text
fe-ai-writer/
├── backend/          FastAPI Python 3.11 (port 8000)
├── frontend/         React 18 TypeScript (port 3000)
├── docs/             Legacy markdown documentation
├── docs-site/        MkDocs Material documentation site
├── alwrity-engineering-docs/   This control plane
├── docker-compose.yml          Local development stack
├── .github/workflows/          CI/CD pipelines
└── ecosystem.config.js         PM2 process manager config
```

## Service matrix

| Service | Port | Framework | Runtime |
|---|---:|---|---|
| Backend API | 8000 | FastAPI | Python 3.11, gunicorn + uvicorn |
| Frontend | 3000 | React 18 | Node 20, react-scripts |
| PostgreSQL | 5432 | PostgreSQL 15 | Alpine container |

## Docker Compose

```yaml
services:
  db:
    image: postgres:15-alpine
    ports: ["5432:5432"]
    environment:
      POSTGRES_DB: alwrity
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes: [postgres_data:/var/lib/postgresql/data]

  backend:
    build: ./backend
    ports: ["8000:8000"]
    volumes: [./backend:/app]
    environment:
      DATABASE_URL: postgresql://postgres:postgres@db:5432/alwrity
    command: uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

**Frontend is NOT included in docker-compose.** Must run separately.

## Startup sequence

```bash
# 1. Start infrastructure + backend
docker-compose up -d

# 2. Start frontend separately
cd frontend && npm install && npm start

# 3. Verify
curl http://localhost:8000/health
open http://localhost:3000
```

## Key env vars

### Backend (`backend/.env`)

| Variable | Purpose | Required |
|---|---|---|
| `GEMINI_API_KEY` | Primary LLM provider | Yes |
| `CLERK_SECRET_KEY` | Authentication | Yes |
| `DATABASE_URL` | PostgreSQL connection | Yes (prod) |
| `EXA_API_KEY` | Neural web search | Yes |
| `OAUTH_TOKEN_ENCRYPTION_KEY` | Fernet key for tokens | Yes |

### Frontend (`frontend/.env`)

| Variable | Purpose |
|---|---|
| `REACT_APP_API_URL` | Backend API URL |
| `REACT_APP_CLERK_PUBLISHABLE_KEY` | Clerk auth key |

## Deployment targets

| Platform | Component | Config |
|---|---|---|
| Docker Compose | Backend + DB | `docker-compose.yml` |
| Vercel | Frontend | `frontend/vercel.json` |
| Render | Backend | `Procfile` |
| PM2 | Process management | `ecosystem.config.js` |

## Smoke sequence

1. `docker-compose up -d` — DB + backend containers start
2. `curl localhost:8000/health` — backend responds
3. `cd frontend && npm start` — frontend starts
4. Open browser — landing page loads, Clerk auth works
5. Login — onboarding wizard appears
