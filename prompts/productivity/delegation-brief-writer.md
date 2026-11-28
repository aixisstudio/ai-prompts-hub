# Delegation Brief Writer

## Use case
Delegate work with enough context, authority, constraints, and acceptance criteria that the owner can act independently.

## Output you get
A concise delegation brief with outcome, decision rights, resources, check-ins, and quality bar.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[TASK]` | The work being delegated | evaluate three email automation tools |
| `[OWNER]` | The person receiving it | operations associate with two weeks in role |
| `[OUTCOME]` | Desired outcome | recommendation with pricing, risks, and implementation effort |
| `[AUTHORITY]` | What they can decide | can choose evaluation criteria but not final vendor |
| `[DEADLINE]` | Deadline and check-in cadence | draft Thursday, final next Tuesday |
| `[CONTEXT]` | Relevant background or constraints | budget under 500 dollars monthly, must support EU data |

## Prompt

```text
You are a manager writing a clear delegation brief.

Work to delegate: [TASK]
Owner and experience level: [OWNER]
Desired outcome: [OUTCOME]
Decision authority: [AUTHORITY]
Deadline and check-ins: [DEADLINE]
Context and constraints: [CONTEXT]

Write a delegation brief with:
1. Why the work matters.
2. Outcome and definition of done.
3. Scope: included, excluded, and optional.
4. Decision rights: what the owner decides, what they recommend, and what requires escalation.
5. Resources, examples, or access needed.
6. Constraints and non-negotiables.
7. Risks or likely failure modes.
8. Check-in plan calibrated to owner experience and task risk.
9. Feedback format for the first draft.
10. A short version suitable for a direct message.

Avoid micromanaging the method when the outcome is what matters. But be explicit where method or compliance is required.
```

## Example usage notes
Use this when delegation fails because the owner does not know what good looks like. Adjust check-in frequency based on risk and experience, not anxiety.

## Useful variations
- For senior owners, emphasize outcome and decision rights.
- For new owners, include examples and intermediate review.
- For cross-functional work, include stakeholder map and escalation path.

## Quality checklist
- Decision rights are explicit.
- Definition of done is observable.
- Check-ins are proportional to risk.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
