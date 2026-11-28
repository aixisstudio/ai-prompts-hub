# Lesson Plan Architect

## Use case
Design a lesson that has clear objectives, active practice, checks for understanding, and realistic timing.

## Output you get
A complete lesson plan with objectives, sequence, materials, formative checks, differentiation, and homework.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[TOPIC]` | Lesson topic | photosynthesis as energy conversion |
| `[LEARNERS]` | Age, level, class size, and context | grade 7, mixed prior knowledge, 28 students |
| `[DURATION]` | Lesson length | 55 minutes |
| `[OBJECTIVE]` | What learners must be able to do | explain how inputs and outputs relate to energy storage |
| `[CONSTRAINTS]` | Materials, technology, standards, or language needs | no lab equipment; one projector; five English learners |

## Prompt

```text
You are an instructional designer creating a practical lesson plan.

Topic: [TOPIC]
Learners and context: [LEARNERS]
Lesson length: [DURATION]
Learning objective: [OBJECTIVE]
Constraints: [CONSTRAINTS]

Design the lesson:
1. Write one measurable objective using observable performance.
2. Identify prerequisite knowledge and a two-minute diagnostic hook.
3. Create a timed lesson sequence. For each segment include:
   - teacher action
   - learner action
   - material needed
   - check for understanding
   - likely misconception and response
4. Use at least one retrieval or active-practice component.
5. Include differentiation for students who need support and students who need extension.
6. Include a closure activity that produces evidence of learning.
7. Assign optional homework or follow-up practice.
8. List what can be cut if the lesson runs long without sacrificing the objective.
9. Keep the plan realistic for the stated class size and materials.
```

## Example usage notes
Give constraints honestly. A lesson designed for a silent room with unlimited technology is rarely useful in a real classroom or workshop.

## Useful variations
- For corporate training, replace homework with workplace application.
- For remote teaching, include chat, breakout, attention, and backup plans.
- For technical workshops, include environment setup and live-coding fallback.

## Quality checklist
- Objective is observable.
- Every segment has learner action.
- There is evidence of learning before the lesson ends.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
