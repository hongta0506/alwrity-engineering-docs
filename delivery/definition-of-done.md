# Definition of Done

Work is `Done` only when all relevant conditions hold:

## Code quality

- Acceptance criteria pass with linked observed evidence.
- Code review completed and approved.
- Lint, type-check, and test checks pass.
- No new warnings or regressions introduced.
- Code follows existing style and conventions.

## Merge and deploy

- Source change merged to intended protected branch.
- CI pipeline passes (lint, build, test).
- Deployment to target environment verified when applicable.

## Evidence

- Commands and observed output attached.
- Browser-visible frontend evidence where applicable.
- Expected side effects verified.
- Monitoring observation window passes when applicable.

## Documentation

- Relevant docs-site pages updated when contracts changed.
- API changes reflected in reference docs.
- Breaking changes noted in changelog.

## Verification

- Every observed defect linked to bug issue with reproduction evidence.
- Rollback target and trigger remain executable.
- No secrets or sensitive values in code or docs.
