# Production Release Runbook

Use with [release policy](../delivery/release-policy.md).

## Safety boundary

Every production action requires explicit human confirmation before execution.

## Entry gates

- Staging evidence passed.
- Reviewed source commit exists on `main`.
- CI passes on `main`.
- All smoke tests pass on staging.

## Procedure

1. Create reviewed PR from `develop` to `main`.
2. All CI checks pass.
3. PR approved and merged.
4. Render/Vercel auto-deploys from `main`.
5. Verify deployment completes successfully.
6. Run production smoke tests.
7. Monitor error rates and performance.
8. Record deployed commit, evidence, and approver.

## Rollback triggers

- Error rate spike
- Performance degradation
- Data integrity issues
- User-reported critical bugs

Follow [rollback runbook](rollback.md).
