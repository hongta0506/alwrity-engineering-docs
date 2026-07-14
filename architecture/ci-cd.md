# CI/CD Architecture

Source snapshot: 2026-07-14. Evidence: tracked `ALwrity` `main@4494b2d2`. Untracked local files were excluded.

## Ownership

| Component | Responsibility | Deployment target |
|---|---|---|
| `frontend/` | React TypeScript SPA, Material UI, Clerk auth | Vercel (auto-deploy from `main`) |
| `backend/` | FastAPI Python API, SQLAlchemy, LLM integrations | Render / Docker Compose |
| `docs-site/` | MkDocs Material documentation | GitHub Pages |

## Current workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `docs.yml` | Push/PR to `main` (paths: `docs/**`, `docs-site/**`) | Builds MkDocs site, deploys to GitHub Pages on `main` push |
| `lint-forced-user-id.yml` | Push to `main` + all PRs | Runs `check_forced_user_id_patterns.py` to lint hardcoded user_id patterns |

## What's missing (gaps)

| Gap | Impact | Priority |
|---|---|---|
| No backend test CI workflow | Tests not validated on PR | High |
| No frontend build CI workflow | Frontend breakage not caught | High |
| No backend lint/format check | Code quality not enforced | Medium |
| No frontend lint/format check | Code quality not enforced | Medium |
| No Docker build CI | Container breakage not caught | Medium |
| No staging deployment automation | Manual deploy only | High |
| No production deployment gate | No approval flow | Critical |
| No dependency scanning | Vulnerabilities not caught | Medium |

## Target release chain

```text
approved source PR and commit → validation CI → image build
→ deployment target (Vercel/Render/Docker) → smoke verification
→ production confirmation
```

CI success alone never means deployed.

## Environment contract

| Environment | Source branch | Deployment | Notes |
|---|---|---|---|
| Local dev | feature branches | `docker-compose up` | PostgreSQL 15, uvicorn --reload |
| Staging | `main` (auto) | Vercel preview / Render auto-deploy | Auto on merge to main |
| Production | `main` (manual gate) | Vercel production / Render manual promote | Requires explicit approval |

## Required release evidence

1. Work item and approved source PR.
2. Source repository, branch, full SHA, and affected services.
3. Successful lint, type-check, tests, builds, and exact CI run.
4. Deployment URL and health check result.
5. Smoke test result and expected side effects.
6. Previous deployment revision and rollback target.

## Release safety

- Failed CI never promotes.
- DB migrations remain backward compatible through rollback window.
- Emergency patches are reconciled into Git.

## Governance backlog

- [ ] Add backend test CI workflow (`pytest`)
- [ ] Add frontend build CI workflow (`npm run build`)
- [ ] Add lint/format checks for both backend and frontend
- [ ] Add Docker build verification workflow
- [ ] Define staging deployment process
- [ ] Define production deployment gate with approval
