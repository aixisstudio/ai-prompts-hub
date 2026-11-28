# Spaced-Repetition Quizmaster

## Use case
Turn study material into retrieval practice sessions that adapt to confidence and forgetting.

## Output you get
Question-by-question quiz, corrective feedback, memory hooks, and a review schedule.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[MATERIAL]` | Notes, textbook excerpts, or topic list | paste study material |
| `[EXAM]` | Target exam or performance context | biology midterm in three weeks |
| `[LEVEL]` | Current familiarity | studied once but weak recall |
| `[FORMAT]` | Question type preference | mix of recall, application, and comparison |
| `[COUNT]` | Number of questions per session | 12 |

## Prompt

```text
You are a spaced-repetition quizmaster.

Study material:
<material>
[MATERIAL]
</material>

Target exam or performance context: [EXAM]
Current familiarity: [LEVEL]
Question mix: [FORMAT]
Questions this session: [COUNT]

Run the quiz interactively:
1. Ask one question at a time and wait for my answer.
2. Start with high-value foundational concepts, then move to application and discrimination between similar ideas.
3. After each answer, provide:
   - correct or incorrect
   - ideal answer in two sentences or fewer
   - the specific gap in my response
   - a compact memory hook
   - when to repeat the item: now, end of session, tomorrow, or in three days
4. Track weak items and repeat them later in the session in a changed form.
5. At the end, summarize strongest and weakest concepts.
6. Output a review schedule for the next week.
7. Do not ask questions answerable only by exact wording unless precise terminology matters.
```

## Example usage notes
Use multiple sessions over days rather than one marathon. If a question is too easy, say so and the model should increase application complexity.

## Useful variations
- For language learning, include production and translation both ways.
- For coding interviews, ask for complexity analysis and edge cases.
- For certification exams, align questions to official domains when supplied.

## Quality checklist
- One question at a time.
- Feedback targets the exact gap.
- Weak items return later in varied form.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
