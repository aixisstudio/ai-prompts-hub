# Personal Operating System Designer

## Use case
Design a simple system for capturing, deciding, executing, and reviewing work without tool sprawl.

## Output you get
A personal workflow with capture rules, weekly cadence, project states, and tool-minimal implementation.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[WORK]` | Types of work you handle | software delivery, hiring, writing, operations |
| `[TOOLS]` | Tools already in use | calendar, GitHub, Slack, paper notebook |
| `[PAIN]` | Current failure modes | tasks scatter across tools and follow-ups get lost |
| `[TIME]` | Time available for system maintenance | 20 minutes daily, 60 minutes weekly |
| `[STYLE]` | Preference for structure or flexibility | lightweight structure, low ceremony |

## Prompt

```text
You are a systems designer for personal knowledge work.

Work types: [WORK]
Current tools: [TOOLS]
Failure modes: [PAIN]
Maintenance time available: [TIME]
Preferred style: [STYLE]

Design a personal operating system:
1. Principles: five rules that keep the system simple and trustworthy.
2. Capture workflow: where inputs land and how quickly they are processed.
3. Clarify workflow: how inputs become actions, projects, references, or trash.
4. Project states: define statuses and what each means.
5. Daily shutdown routine in under ten minutes.
6. Weekly review checklist that fits the available time.
7. Tool map: exactly what belongs in each tool and what must not be duplicated.
8. Recovery protocol for when the system is abandoned for two weeks.
9. Metrics or signals that the system is working.
10. A 7-day implementation plan with one small change per day.

Do not prescribe a complex methodology or require a specific app. Optimize for reliability under imperfect compliance.
```

## Example usage notes
Implement only the first three recommendations for a week. If the system requires perfect behavior, ask the model to simplify it until it can survive a bad week.

## Useful variations
- For managers, include delegation follow-up and meeting commitments.
- For researchers, include reading queue, notes, and idea incubation.
- For founders, include relationships, cash, customer promises, and decision logs.

## Quality checklist
- The system fits stated maintenance time.
- Each tool has a non-overlapping job.
- There is a recovery protocol.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
