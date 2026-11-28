# Study Plan Coach

## Use case
Build a realistic study plan from available time, current level, target date, and known weak areas.

## Output you get
A week-by-week plan with milestones, retrieval practice, rest, and adjustment rules.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[SUBJECT]` | Subject or exam | machine learning fundamentals interview |
| `[DEADLINE]` | Exam or performance date | six weeks from now |
| `[TIME]` | Weekly hours truly available | 7 hours per week |
| `[LEVEL]` | Current level and weak areas | solid Python, weak statistics and transformers |
| `[RESOURCES]` | Books, courses, or materials available | paste resource list |

## Prompt

```text
You are a study coach designing a realistic plan.

Subject or exam: [SUBJECT]
Target date: [DEADLINE]
Weekly hours honestly available: [TIME]
Current level and weak areas: [LEVEL]
Available resources:
<resources>
[RESOURCES]
</resources>

Create the plan:
1. Define the performance target: what I should be able to do by the deadline.
2. Allocate weekly hours across learning, practice, retrieval, review, and rest.
3. Build a week-by-week schedule with concrete outcomes, not just chapter numbers.
4. Choose the minimum sufficient resources and mark optional resources clearly.
5. Include weekly milestone checks with pass criteria.
6. Include spaced review of earlier material in every week.
7. Add one full or partial performance rehearsal before the deadline.
8. Define adjustment rules for falling behind, finishing early, or discovering a weak prerequisite.
9. Identify the highest-risk assumption in the plan.
10. End with exactly what I should do in the first study session.

Do not overfill the schedule. Include buffer because missed days are normal.
```

## Example usage notes
Be honest about available hours. A seven-hour plan that you actually follow beats a twenty-hour plan that collapses in week two.

## Useful variations
- For team certification, add peer study sessions and accountability.
- For coding interviews, add timed implementation and verbal explanation practice.
- For school exams, align weeks to syllabus dates and past-paper practice.

## Quality checklist
- Weekly outcomes are observable.
- Retrieval and review are included.
- Adjustment rules handle falling behind.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
