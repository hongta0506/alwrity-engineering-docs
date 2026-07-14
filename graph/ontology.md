# Knowledge Graph Ontology

Graph supports discovery and traceability. It never overrides source repositories or live state.

## Node types

| Type | Key properties |
|---|---|
| `Repository` | name, default branch |
| `Service` | name, runtime, owning directory |
| `Workflow` | path, trigger |
| `SourceCommit` | SHA, branch, repository |
| `WorkflowRun` | status, conclusion |
| `Image` | registry, tag, digest |
| `Issue` | number, status, acceptance criteria |
| `PullRequest` | number, base, head, state |
| `ADR` | path, status, decision |
| `Runbook` | path, scope |
| `Evidence` | type, URI, observed value |
| `Feature` | name, capability, owning service |

## Edge types

```text
Repository OWNS Service
Repository DEFINES Workflow
SourceCommit TRIGGERS WorkflowRun
WorkflowRun BUILDS Image
Issue IMPLEMENTED_BY PullRequest
PullRequest CONTAINS SourceCommit
Issue VERIFIED_BY Evidence
ADR GOVERNS Repository|Service
Runbook OPERATES Service
Issue BLOCKED_BY Issue
Feature USES Service
```

## Authority order

- Code behavior: owning source repository.
- CI/CD behavior: current `.github/workflows`.
- Desired deployment: Render/Vercel configuration.
- Live state: deployed application.
- Policy/architecture: this repository.
