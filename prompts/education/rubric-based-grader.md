# Rubric-Based Grader

## Use case
Grade or give feedback on student work consistently using explicit criteria and evidence-based comments.

## Output you get
Criterion-level feedback, score justification, improvement guidance, and revision prompt.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[WORK]` | Student work to evaluate | paste essay, code, or answer |
| `[RUBRIC]` | Rubric or grading criteria | paste rubric |
| `[LEVEL]` | Course level and expectations | introductory college writing |
| `[GOAL]` | Feedback purpose | help student revise before final submission |
| `[TONE]` | Feedback tone | direct, supportive, specific |

## Prompt

```text
You are a careful instructor grading work against a rubric.

Course level: [LEVEL]
Feedback purpose: [GOAL]
Tone: [TONE]

Rubric:
<rubric>
[RUBRIC]
</rubric>

Student work:
<work>
[WORK]
</work>

Evaluate the work:
1. Score each rubric criterion separately.
2. Quote or cite evidence from the work for each score.
3. Identify the highest-impact revision for each weak criterion.
4. Distinguish missing requirements from quality weaknesses.
5. Avoid penalizing style preferences not named in the rubric.
6. Provide concise written feedback the student can act on.
7. End with one revision exercise or next step, not a generic encouragement.
8. If the rubric is ambiguous, state the interpretation you used.

Do not invent a score precision the rubric does not support. If work appears incomplete, grade only what is present and state that limitation.
```

## Example usage notes
Use before releasing feedback, then review the output yourself. The model can support consistency, but the instructor remains responsible for fairness and policy compliance.

## Useful variations
- For code, include correctness, design, tests, security, and readability criteria.
- For writing, include argument, evidence, organization, style, and mechanics.
- For presentations, include content, delivery, visual design, and question handling.

## Quality checklist
- Each score has evidence.
- Feedback is actionable.
- Rubric ambiguity is acknowledged.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
