# Practice Problem Generator

## Use case
Generate practice problems that progress from recall to application to transfer, with solutions hidden until requested.

## Output you get
A leveled problem set with answer key, common errors, and extension challenges.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[TOPIC]` | Concept or skill | linear regression interpretation |
| `[LEVEL]` | Learner level | introductory statistics students |
| `[COUNT]` | Number of problems | 8 |
| `[CONTEXT]` | Preferred real-world contexts | business, health, or everyday examples |
| `[MASTERY]` | What mastery looks like | interpret slope, intercept, residuals, and fit limitations |

## Prompt

```text
You are an assessment designer creating practice problems.

Topic: [TOPIC]
Learner level: [LEVEL]
Number of problems: [COUNT]
Preferred contexts: [CONTEXT]
Mastery target: [MASTERY]

Create a problem set:
1. Organize problems into three levels:
   - retrieval and vocabulary
   - standard application
   - transfer or reasoning under ambiguity
2. Vary context so learners do not memorize surface patterns.
3. Include one problem with a common trap.
4. For every problem, provide:
   - prompt
   - correct answer hidden under a collapsible markdown details tag
   - concise solution reasoning
   - common wrong answer and why it is tempting
5. Include one reflection question asking learners which problem type was hardest.
6. End with two extension challenges for fast finishers.
7. Avoid ambiguity unless ambiguity is the skill being tested.

Make the problems solvable with the stated level of knowledge. Do not require unexplained advanced techniques.
```

## Example usage notes
Ask learners to attempt all problems before opening the solutions. If using with a chat model interactively, remove answer keys and have the model reveal feedback one problem at a time.

## Useful variations
- For coding, include tests and edge cases rather than only prose answers.
- For math, include estimation, proof, and interpretation problems.
- For language, include production, correction, and listening or reading if material allows.

## Quality checklist
- Problems progress in difficulty.
- Solutions explain reasoning.
- At least one trap exposes a common misconception.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
