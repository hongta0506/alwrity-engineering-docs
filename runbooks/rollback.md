# Rollback Runbook

## Trigger

Incident owner declares rollback and identifies affected environment.

## Assessment

1. Identify last known-good commit.
2. Check if DB migration is involved and whether it's reversible.
3. Determine rollback scope (backend only, frontend only, or both).

## Frontend rollback (Vercel)

1. Go to Vercel dashboard > Deployments.
2. Find last known-good deployment.
3. Click "Promote to Production".
4. Verify frontend smoke tests.

## Backend rollback (Render)

1. Go to Render dashboard > Backend service.
2. Trigger redeploy with previous commit SHA.
3. Or: `git revert <commit>` on `main`, push, auto-deploys.
4. Verify backend health endpoint and smoke tests.

## Database rollback

1. Identify migration to reverse.
2. Run reverse SQL script from `backend/database/migrations/`.
3. Verify data integrity.
4. Restart backend.

## Failure branches

- If migration blocks rollback: stop, assess data state, escalate.
- If only partial rollback possible: document scope, verify compatible state.

## Closeout

Record trigger, restored commit, evidence, residual risk, and follow-up issues.
