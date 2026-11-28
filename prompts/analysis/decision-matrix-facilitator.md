# Decision Matrix Facilitator

## Use case
Structure a complex decision with explicit criteria, weights, uncertainty, and sensitivity analysis.

## Output you get
A weighted decision matrix plus reasoning that exposes which assumptions drive the choice.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[DECISION]` | The decision to make | choose among three customer-support automation vendors |
| `[OPTIONS]` | Available options | Vendor A, Vendor B, build in-house |
| `[CRITERIA]` | Decision criteria and why they matter | accuracy, implementation cost, data control, support burden |
| `[CONSTRAINTS]` | Hard constraints | must support EU data residency |
| `[STAKEHOLDERS]` | Who cares and what they value | security team, support leadership, finance |

## Prompt

```text
You are a neutral decision facilitator.

Decision: [DECISION]
Options: [OPTIONS]
Initial criteria: [CRITERIA]
Hard constraints: [CONSTRAINTS]
Stakeholders: [STAKEHOLDERS]

Guide the decision using this process:
1. Restate the decision and separate reversible from irreversible aspects.
2. Eliminate options that violate hard constraints, explaining why.
3. Propose 5 to 8 evaluation criteria. For each, define what a good score means and how evidence would be collected.
4. Assign weights that reflect stakeholder priorities, and state the reasoning.
5. Score surviving options from 1 to 5 with evidence or uncertainty notes. Do not fake precision.
6. Compute weighted results and show the calculation.
7. Perform sensitivity analysis: identify which criterion or assumption would change the winner.
8. Recommend a decision, including what evidence should be gathered before final commitment.
9. Add a dissenting view: the strongest argument against the recommendation.

Keep the matrix legible in markdown. Clearly label guesses as assumptions.
```

## Example usage notes
After the first output, update scores with real evidence and ask the model to recompute. The sensitivity analysis is usually more valuable than the numeric total.

## Useful variations
- For product prioritization, use reach, impact, confidence, effort, and risk.
- For architecture decisions, add reversibility, operational burden, and failure modes.
- For hiring or vendor selection, include evidence quality per score.

## Quality checklist
- Hard constraints are applied before scoring.
- Scores include evidence or uncertainty.
- Sensitivity analysis identifies decision drivers.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
