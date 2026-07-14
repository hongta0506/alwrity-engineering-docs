# Staging Release Runbook

Use with [release policy](../delivery/release-policy.md).

## Entry gates

- Approved source PR merged to `develop`.
- CI pipeline passes (lint, build, test).
- No failing checks on the PR.

## Procedure

1. Merge approved PR to `develop`.
2. Render/Vercel auto-deploys from `develop` branch.
3. Wait for deployment to complete.
4. Run smoke tests against staging URL.
5. Verify: landing page, login, onboarding wizard, core features.
6. Record deployment commit, platform dashboard evidence, and smoke result.

## Smoke checklist

- [ ] Landing page loads
- [ ] Clerk authentication works
- [ ] Onboarding wizard renders
- [ ] SEO Dashboard accessible
- [ ] Blog Writer accessible
- [ ] No console errors in browser

## Abort or rollback

Stop on: deployment failure, smoke failure, unexpected behavior. Follow [rollback runbook](rollback.md).
