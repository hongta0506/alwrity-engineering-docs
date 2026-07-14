# Agent Policy

Before non-trivial work:

1. Read this repository index and relevant architecture docs.
2. Locate or create work item in GitHub Issues.
3. Confirm item is `Ready`, unblocked, or already assigned.
4. Read acceptance criteria, dependencies, and rollback plan.
5. Map affected services, APIs, databases, and environments.
6. Claim item before editing; avoid duplicate agents.
7. Keep issue state aligned with actual phase.
8. Attach commands and observed evidence before `Done`.

## Repository boundaries

- `fe-ai-writer` owns all source: backend, frontend, docs, infrastructure.
- `alwrity-engineering-docs` owns cross-cutting architecture, policy, ADRs, and runbooks.

Single-repo architecture. No cross-repo coordination needed.

## Operations and permission

- Read-only local inspection may use exploratory exception.
- Mutation of GitHub, remote branches, Render, Vercel, or production requires user confirmation.
- Never expose credentials.
- Never run destructive production commands without explicit confirmation.

## CI/CD investigation

Trace source commit -> CI run -> deployment -> smoke result. Current files override stale docs.
