# Requirement Discovery and Debate

No non-trivial implementation starts from raw user request. Convert request into reviewable requirement first.

## Intake flow

```text
user request -> problem framing -> relationship map -> brainstorm
-> assumptions and Q&A -> options/debate -> reviewed requirement
-> Ready work item -> implementation -> verification -> release evidence
```

## Requirement record

Create one GitHub Issue. Record:

- Problem, affected users, impact, and current evidence.
- Desired outcome and measurable acceptance criteria.
- Owning services, APIs, databases, and linked implementation work.
- In-scope and out-of-scope behavior.
- Constraints: security, compatibility, environment.
- Assumptions with evidence or validation owner.
- Open questions and decision deadline.
- Options considered, trade-offs, and recommendation.
- Verification plan and rollback.

## Q&A protocol

Each question includes:

- `Q-ID`
- Question and why decision matters.
- Options with impact.
- Proposed default, if safe.
- Status: `Open`, `Answered`, `Superseded`.

Blocking questions prevent `Ready`.

## Agent debate

Use independent agent/reviewer for high-risk work.

Debate record includes:

1. Proposal and evidence.
2. Strongest counterproposal.
3. Failure modes and affected contracts.
4. Decision and rejected alternatives.
