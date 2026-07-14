# ALwrity Engineering Control Plane

Cross-repository architecture, SDLC governance, delivery planning, runbooks, and knowledge-graph contracts for ALwrity.

**Delivery board:** https://github.com/users/hongta0506/projects/6

## Start here

- [CI/CD architecture](architecture/ci-cd.md)
- [Local development architecture](architecture/local-development.md)
- [Requirement discovery and debate](delivery/requirement-discovery.md)
- [Work-item lifecycle](delivery/work-item-lifecycle.md)
- [Definition of Ready](delivery/definition-of-ready.md)
- [Definition of Done](delivery/definition-of-done.md)
- [Release policy](delivery/release-policy.md)
- [Agent policy](delivery/agent-policy.md)
- [Service catalog](architecture/service-catalog.md)
- [Data topology](architecture/data-topology.md)
- [External providers](architecture/external-providers.md)
- Repository profiles: [backend](architecture/repositories/alwrity-backend.md), [frontend](architecture/repositories/alwrity-frontend.md)
- Runbooks: [staging release](runbooks/staging-release.md), [production release](runbooks/production-release.md), [rollback](runbooks/rollback.md), [secret exposure](runbooks/secret-exposure.md)
- ADRs: [LLM provider routing](architecture/adr/ADR-0001-llm-provider-routing.md)
- [Sprint plan](planning/sprints.md)
- [Graph ontology](graph/ontology.md)

## Authority boundaries

Use central + local ownership. Do not duplicate detailed contracts across repositories.

- Cross-repository architecture, service relationships, requirements, delivery policy, ADRs, and runbooks: this repository.
- Module-local behavior, API contracts, build/test commands, migrations, and implementation details: owning source repository (`AJaySi/ALwrity`).
- Executable CI/CD behavior: current `.github/workflows` in source repository.
- Desired release state: deployment target (Vercel for frontend, Render/Docker for backend).
- Live state: observed deployment evidence; drift does not silently redefine desired architecture.
- Work acceptance: GitHub Issues and Project fields.
- Knowledge graph: discovery index with provenance, never replacement for source.

When sources conflict, stop and open a work item. Contract changes update central docs before or with implementation; code-local changes update owning repository docs.

## Repository structure

```text
ALwrity (fe-ai-writer)
├── backend/          # FastAPI Python backend
├── frontend/         # React TypeScript frontend
├── docs-site/        # MkDocs user-facing documentation
├── docs/             # Internal developer documentation
└── alwrity-engineering-docs/  # This repository (engineering control plane)
```
