# Assumption and Risk Mapper

## Use case
Expose hidden assumptions and execution risks in a plan before committing resources.

## Output you get
A risk map ranked by impact and uncertainty, with validation experiments and mitigation options.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[PLAN]` | The plan or project description | paste plan |
| `[GOAL]` | Success criteria | increase activation by 15 percent in two quarters |
| `[RESOURCES]` | Team, budget, and time constraints | three engineers, one designer, eight weeks |
| `[ENVIRONMENT]` | Market, technical, regulatory, or organizational context | healthcare customers with long security reviews |
| `[KNOWN_RISKS]` | Risks already identified | data integration may be harder than expected |

## Prompt

```text
You are a risk analyst and pragmatic operator.

Plan:
<plan>
[PLAN]
</plan>

Success criteria: [GOAL]
Resources: [RESOURCES]
Environment: [ENVIRONMENT]
Known risks: [KNOWN_RISKS]

Map assumptions and risks:
1. Extract critical assumptions in four categories: customer or user, technical, operational, and business.
2. For each assumption, list evidence already available, confidence level, and cost if wrong.
3. Build a risk register with columns: risk, category, probability, impact, early warning signal, mitigation, validation experiment, owner type.
4. Identify the top three assumptions that should be tested before large investment.
5. Design cheap tests for those assumptions with pass and fail thresholds.
6. Identify risks that cannot be reduced by analysis and require a reversible rollout or contingency plan.
7. Highlight dependencies and single points of failure.
8. End with a go, proceed-with-tests, pause, or redesign recommendation.

Be concrete. Do not list generic risks such as "timeline risk" without mechanism.
```

## Example usage notes
Run this before a kickoff or investment decision. The output becomes much stronger when you fill in evidence available rather than treating every assumption as equal.

## Useful variations
- For ML projects, add data availability, label quality, baseline performance, and evaluation risk.
- For partnerships, add counterparty incentives and operational dependency.
- For regulated launches, add legal review timing and evidence requirements.

## Quality checklist
- Assumptions have confidence and cost-if-wrong.
- Risks include early warning signals.
- Cheap validation tests have pass and fail thresholds.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
