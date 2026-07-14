# ALwrity Engineering Agent Contract

Before non-trivial work:

1. Read this repository index and relevant architecture docs.
2. Locate or create work item in GitHub Issues.
3. Confirm item is `Ready`, unblocked, or already assigned.
4. Read acceptance criteria, dependencies, and rollback plan.
5. Map affected services, APIs, databases, and environments.
6. Claim item before editing; avoid duplicate agents.
7. Update docs when contract or design changes.
8. Attach commands and observed evidence before `Done`.

## Repository

- `fe-ai-writer`: backend (FastAPI), frontend (React), docs, infrastructure
- `alwrity-engineering-docs`: architecture, policy, ADRs, runbooks (this repo)

## Safety

- Never expose credentials.
- Never run destructive production commands without explicit confirmation.
- Current files override stale docs.
- Every production action requires explicit human confirmation.
