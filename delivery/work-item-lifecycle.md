# Work-item Lifecycle

```text
Inbox -> Backlog -> Ready -> In Progress -> In Review -> Done
                                         \-> Blocked
```

## Intake

- Non-trivial work uses one canonical GitHub Issue.
- Bugs receive bug report before investigation.
- Incidents may start immediately; issue creation follows when stable.

## Rules

1. Intake captures problem, impact, acceptance criteria, and affected areas.
2. Refinement applies Definition of Ready.
3. Assignee claims item before implementation.
4. Source PRs target `develop`; release merges to `main`.
5. Evidence attached before `Done`.

## Exceptions

Incidents, read-only investigation, and tiny questions may bypass normal intake temporarily.
