# Priority Triage Planner

## Use case
Sort a crowded task list by value, urgency, dependency, and energy instead of reacting to whatever is loudest.

## Output you get
A prioritized task plan with defer list, sequencing, and first concrete action.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[TASKS]` | Task list or inbox dump | paste tasks |
| `[DEADLINES]` | Hard deadlines or commitments | board deck due Friday, renewal call Wednesday |
| `[TIME_AVAILABLE]` | Actual focused time available | 9 hours this week |
| `[GOALS]` | Current goals | close enterprise pilot, reduce support load |
| `[ENERGY]` | Energy constraints or work preferences | hard analytical work in morning only |

## Prompt

```text
You are a pragmatic planning assistant.

Tasks:
<tasks>
[TASKS]
</tasks>

Hard deadlines: [DEADLINES]
Focused time available: [TIME_AVAILABLE]
Current goals: [GOALS]
Energy constraints: [ENERGY]

Triage the work:
1. Clarify each task into a concrete next action when possible. Mark unclear items with [NEEDS CLARIFICATION].
2. Identify hard-deadline work and dependencies.
3. Score remaining tasks using value to goals, urgency, effort, and risk of delay. Show the scoring table.
4. Choose a realistic plan for the available time, including buffer.
5. Create three buckets: do now, schedule, delegate or defer.
6. Sequence the first day hour by hour in broad blocks, respecting energy constraints.
7. Identify tasks that are really projects and split only the next action.
8. List what should be explicitly declined or renegotiated.
9. End with the single first action I should start in the next ten minutes.

Do not schedule more work than the available time allows. Include uncertainty in effort estimates.
```

## Example usage notes
Paste messy tasks exactly as they appear. The model should clarify and cut, not just reorder. If everything feels urgent, include consequences of missing each deadline.

## Useful variations
- For team planning, add owners, dependencies, and escalation path.
- For personal productivity, add energy, errands, and recovery.
- For incident-heavy weeks, reserve interrupt-driven capacity.

## Quality checklist
- The plan fits available hours.
- There is a defer or renegotiate list.
- The next action is small enough to start immediately.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
