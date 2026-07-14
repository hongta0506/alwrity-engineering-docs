# fe-ai-writer Repository Profile

Static source profile: 2026-07-14. Evidence: tracked `main@4494b2d2`.

## Responsibility

Monorepo owning backend (FastAPI), frontend (React), documentation, infrastructure config, and all CI/CD workflows. ALwrity is an AI-powered digital marketing platform.

## Structure

```text
fe-ai-writer/
├── backend/          FastAPI Python 3.11, 30+ service modules
├── frontend/         React 18 TypeScript, 39+ feature components
├── docs/             Legacy markdown documentation (300+ files)
├── docs-site/        MkDocs Material documentation site
├── docker-compose.yml
├── .github/workflows/
│   ├── docs.yml      MkDocs build + GitHub Pages deploy
│   └── lint-forced-user-id.yml  Backend lint check
└── ecosystem.config.js         PM2 config
```

## Tech stack

| Layer | Technology |
|---|---|
| Backend | FastAPI, Python 3.11, SQLAlchemy, PostgreSQL 15 |
| Frontend | React 18, TypeScript, MUI v5, Zustand, React Query |
| Auth | Clerk |
| Payments | Stripe |
| AI | Gemini (primary), HuggingFace, OpenAI, WaveSpeed |
| CI/CD | GitHub Actions, Render, Vercel |
| Docker | docker-compose (backend + DB) |

## CI/CD workflows

| Workflow | Trigger | Action |
|---|---|---|
| `docs.yml` | Push/PR to `main` (docs paths) | Build MkDocs, deploy to GitHub Pages |
| `lint-forced-user-id.yml` | Push to `main` + all PRs | Lint for hardcoded user_id patterns |

## Known gaps

- No automated backend test pipeline.
- No automated frontend test/lint pipeline.
- No build validation for frontend in CI.
- Docker Compose does not include frontend.

Tracked in central [CI/CD architecture](../ci-cd.md).
