# Root-Cause Analysis Facilitator

## Use case
Run a disciplined post-incident or problem analysis without jumping to a single convenient cause.

## Output you get
Timeline, contributing factors, evidence gaps, corrective actions, and prevention tests.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[INCIDENT]` | What happened and observed impact | payment webhook processing delayed for 42 minutes |
| `[TIMELINE]` | Known events and timestamps | paste timeline |
| `[SYSTEM]` | Systems and teams involved | payment gateway, queue workers, on-call team |
| `[DATA]` | Logs, metrics, or notes available | paste relevant summaries |
| `[BLAMELESS_RULE]` | Cultural constraint | focus on system conditions, not individual blame |

## Prompt

```text
You are facilitating a blameless root-cause analysis.

Incident and impact: [INCIDENT]
Systems and teams: [SYSTEM]
Cultural rule: [BLAMELESS_RULE]

Timeline:
<timeline>
[TIMELINE]
</timeline>

Evidence and notes:
<data>
[DATA]
</data>

Facilitate the analysis:
1. Restate impact in user or business terms.
2. Build a clean timeline with observed facts, inferred events, and unknowns separated.
3. Identify contributing factors across code, data, process, environment, alerts, staffing, and external dependencies.
4. Use a five-whys or causal-chain view, but avoid forcing one linear cause when multiple conditions combined.
5. For each factor, include supporting evidence and confidence.
6. List detection gaps and mitigation gaps.
7. Recommend corrective actions using this format: action, owner type, deadline type, risk reduced, and verification method.
8. Distinguish immediate fixes from systemic prevention.
9. Write a short incident summary suitable for stakeholders.

Avoid blame language. Do not call human error a root cause without explaining the system conditions that made the error likely.
```

## Example usage notes
Paste as much objective timeline data as possible. The best corrective actions are verifiable, such as adding a saturation alert, rather than vague commitments to be careful.

## Useful variations
- For security incidents, include blast radius, evidence preservation, and disclosure workflow.
- For data incidents, include reconciliation and downstream correction.
- For repeated incidents, add trend analysis and prior action effectiveness.

## Quality checklist
- Observed facts and inference are separate.
- Contributing factors are system-oriented.
- Corrective actions have verification methods.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
