# Implementation Plan Generator

## Use case
Turn a feature request into an implementation plan that a team can estimate, review, and execute.

## Output you get
A scoped plan with architecture, tasks, migration strategy, tests, risks, and rollout.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[FEATURE]` | The feature request | team-level audit log export |
| `[USERS]` | Users and use cases | admins exporting security events for compliance |
| `[SYSTEM]` | Existing architecture and constraints | Django monolith, PostgreSQL, background workers |
| `[SCALE]` | Volume and performance requirements | up to 10 million events per customer |
| `[DEADLINE]` | Time or staffing constraints | two engineers, four weeks |

## Prompt

```text
You are a technical lead writing an implementation plan for a production feature.

Feature request: [FEATURE]
Users and use cases: [USERS]
Existing system and constraints: [SYSTEM]
Scale and performance requirements: [SCALE]
Deadline or staffing constraints: [DEADLINE]

Produce a plan with these sections:
1. Problem restatement and non-goals.
2. User workflows, including edge and failure workflows.
3. Proposed architecture and data model.
4. Implementation tasks broken into mergeable units. Include dependencies between tasks.
5. Migration or backfill strategy if data changes are needed.
6. Security, privacy, authorization, and abuse considerations.
7. Test plan: unit, integration, migration, load, and acceptance tests.
8. Observability: logs, metrics, audit events, alerts, and dashboards.
9. Rollout plan: feature flags, percentage rollout, rollback, and operational readiness.
10. Risks and tradeoffs, with explicit recommendation.
11. Estimation table with confidence level and unknowns.

Do not pad the plan. Make tradeoffs explicit. If a simpler architecture meets the requirement, recommend it.
```

## Example usage notes
Use the output as a design-review starting point. Ask a second pass: "Attack this plan as a skeptical staff engineer" to expose hidden coupling or missing migration risk.

## Useful variations
- For ML features, add data quality, evaluation, fallback behavior, and model monitoring.
- For platform work, add tenant isolation and backward compatibility.
- For prototypes, ask for the smallest proof-of-value path and explicit throwaway boundaries.

## Quality checklist
- Non-goals are explicit.
- Tasks are small enough to merge independently.
- Rollout and rollback are designed, not implied.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
