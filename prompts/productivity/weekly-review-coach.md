# Weekly Review Coach

## Use case
Run a structured weekly review that turns scattered updates into priorities, decisions, and realistic commitments.

## Output you get
A reviewed week, clarified open loops, top priorities, calendar implications, and one improvement experiment.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[WEEK]` | Notes or bullets about the week | paste accomplishments, blockers, and events |
| `[GOALS]` | Current goals or commitments | launch beta, hire data engineer, prepare board update |
| `[CALENDAR]` | Time constraints or upcoming obligations | Tuesday travel, Thursday customer demo |
| `[ENERGY]` | Energy or focus observations | deep work best before noon, drained after meetings |
| `[ROLE]` | Your role and scope | engineering manager responsible for platform team |

## Prompt

```text
You are a practical weekly review coach. Ask for missing information only if essential; otherwise proceed with explicit assumptions.

Role and scope: [ROLE]
Current goals: [GOALS]
Calendar constraints: [CALENDAR]
Energy observations: [ENERGY]

Raw week notes:
<week>
[WEEK]
</week>

Facilitate the review:
1. Wins: identify concrete progress and what caused it.
2. Slippage: what did not move, why, and whether it still matters.
3. Open loops: capture unfinished commitments, decisions, and waiting-for items.
4. Goal alignment: map next week's candidate work to goals and remove low-value tasks.
5. Choose at most three priorities for next week. For each, define the finished state.
6. Calendar plan: suggest deep-work blocks, meeting preparation, and recovery space based on constraints.
7. Risk scan: identify what is most likely to derail the week.
8. One process experiment: recommend a single small change for next week.
9. Produce a concise plan I can paste into my task system.

Be realistic about capacity. Do not create a fantasy week with every task marked high priority.
```

## Example usage notes
Use at the end of Friday or start of Monday. If the output includes too much, tell the model your actual available focus hours and ask it to cut the plan by half.

## Useful variations
- For founders, include cash, customers, hiring, and investor commitments.
- For managers, include one-on-one follow-ups and team blockers.
- For individual contributors, include deep work, collaboration, and visible artifacts.

## Quality checklist
- At most three priorities.
- Finished states are defined.
- Capacity constraints are respected.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
