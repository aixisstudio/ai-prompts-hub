# Project Brief Builder

## Use case
Turn a fuzzy project idea into a one-page brief that aligns scope, owner, milestones, and success criteria.

## Output you get
A concise project brief with problem, outcomes, scope, non-goals, stakeholders, milestones, and risks.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[PROJECT]` | Project name or idea | migrate reporting dashboard to new data model |
| `[PROBLEM]` | Problem or opportunity | current dashboard is slow and metrics are inconsistent |
| `[SUCCESS]` | What success looks like | p95 dashboard load under 3 seconds and one shared metric definition |
| `[STAKEHOLDERS]` | People involved or affected | analytics team, customer success, finance |
| `[CONSTRAINTS]` | Deadline, staffing, technical, or policy constraints | must finish before quarterly reporting cycle |

## Prompt

```text
You are a program manager drafting a crisp project brief.

Project: [PROJECT]
Problem or opportunity: [PROBLEM]
Success criteria: [SUCCESS]
Stakeholders: [STAKEHOLDERS]
Constraints: [CONSTRAINTS]

Create a one-page brief:
1. Problem statement in two sentences, including cost of doing nothing.
2. Desired outcomes, separated from outputs.
3. Scope: in scope, out of scope, and unresolved scope questions.
4. Users or stakeholders and what each needs.
5. Proposed milestones with rough dates or ordering. Use ranges when certainty is low.
6. Dependencies and decisions needed before work starts.
7. Risks and mitigation, focusing on mechanisms rather than generic worry.
8. Measurement plan: how we will know the project worked.
9. Owner, contributors, and escalation path.
10. A five-sentence summary suitable for leadership.

Keep the brief short enough that people will read it. Mark missing information with [UNKNOWN].
```

## Example usage notes
Use before project kickoff. The unresolved scope questions are often the most valuable output because they prevent false alignment.

## Useful variations
- For an experiment, include hypothesis, threshold, and stop criteria.
- For a migration, include rollback, data validation, and customer impact.
- For a cross-functional launch, include legal, support, analytics, and enablement dependencies.

## Quality checklist
- Outcomes are distinct from outputs.
- Non-goals are explicit.
- Missing information is visible.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
