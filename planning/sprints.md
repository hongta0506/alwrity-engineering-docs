# Sprint Plan

Two-week cadence recommended. Only `Ready`, unblocked items enter sprint.

## Sprint 0 -- Foundation / Control Plane

**Goal:** Establish engineering control plane and delivery governance.

### Canonical work

- Engineering control plane documentation (this repo)
- Repository profile and ownership
- Operational runbooks

### Outcomes

- Architecture docs published (CI/CD, service catalog, data topology, local dev)
- Delivery process defined (DoR, DoD, lifecycle, release policy, agent policy)
- Issue templates and PR template configured
- Runbooks for staging, production, rollback, secret exposure

### Acceptance

- Every work item has owner, acceptance criteria, risk, and verification plan.
- Agents claim only `Ready` work.
- Release work cannot reach `Done` without evidence.

## Sprint 1 -- CI/CD Pipeline

**Goal:** Automated build, test, and deployment pipeline.

### Canonical work

- Add backend test pipeline (pytest in CI)
- Add frontend lint + test pipeline (ESLint + Jest in CI)
- Add build validation for both backend and frontend
- Include frontend in docker-compose

### Outcomes

- PRs blocked on failing tests
- Automated lint checks on frontend
- Full local dev stack via `docker-compose up`

### Acceptance

- CI blocks merge on test/lint failure.
- Local dev reproduces full stack from clean clone.
- Frontend and backend build successfully in CI.

## Sprint 2 -- Documentation Completion

**Goal:** Complete docs-site coverage for all features.

### Canonical work

- Add docs for Facebook Writer, LinkedIn Writer
- Add docs for Video Studio, YouTube Studio, Story Writer
- Add docs for Campaign Creator, Content Gap Analyzer
- Add docs for Scheduler, Intelligence/Agents, Research

### Outcomes

- All features with code have corresponding docs-site pages
- `mkdocs.yml` nav updated with new pages
- No broken links in documentation

### Acceptance

- Every feature with `backend/services/` or `backend/api/` has a docs page.
- All nav entries resolve without 404.
- Documentation reflects actual code behavior.

## Backlog

- Knowledge graph for dependency tracking
- Automated release evidence collection
- Incident and SLO integration
- Performance monitoring dashboard
