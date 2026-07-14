# Release Policy

## Environment lanes

| Lane | Source branch | Deployment target | Image/build |
|---|---|---|---|
| Local dev | any | Docker Compose | `docker-compose up --build` |
| Staging | `develop` | Render (backend) + Vercel (frontend) | CI-built artifacts |
| Production | `main` | Render (backend) + Vercel (frontend) | CI-built artifacts |

## Branch contract

- Topic branches target `develop` through reviewed PRs.
- `develop` merges to `main` through reviewed PR with passing CI.
- Source workflows must not directly bypass review.

## Promotion gates

- CI must pass: lint (`check_forced_user_id_patterns.py`), build, tests.
- Staging must verify before production.
- Failed CI must not promote.

## Release evidence

1. Source branch, PR, and full SHA.
2. Successful CI run.
3. Deployment platform confirmation (Render/Vercel dashboard).
4. Smoke test result and monitoring observation.

## Compatibility

- DB migrations must remain backward compatible.
- API changes must support existing clients through deprecation window.
- Breaking changes require version bump and migration guide.

## Rollback

- Backend: Render redeploy to previous commit or `git revert` + push.
- Frontend: Vercel rollback to previous deployment.
- Database: manual SQL rollback using migration scripts.
