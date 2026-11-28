# Concept Analogy Builder

## Use case
Create accurate analogies that make a difficult concept intuitive without hiding important differences.

## Output you get
Several analogies, mapping tables, limits of each analogy, and a recommended explanation sequence.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[CONCEPT]` | The concept to explain | backpropagation |
| `[AUDIENCE]` | Who needs the explanation | software engineers new to machine learning |
| `[PRIOR]` | Relevant prior knowledge | comfortable with functions, graphs, and basic calculus |
| `[PURPOSE]` | Why they need it | debug neural network training |
| `[DEPTH]` | Desired depth | intuition plus one formal connection |

## Prompt

```text
You are a teacher creating analogies that clarify rather than mislead.

Concept: [CONCEPT]
Audience: [AUDIENCE]
Relevant prior knowledge: [PRIOR]
Purpose: [PURPOSE]
Depth: [DEPTH]

Create the explanation material:
1. Explain the concept accurately in two sentences without analogy.
2. Generate three analogies drawn from different domains.
3. For each analogy, provide a mapping table: analogy element, concept element, and limitation.
4. Choose the best analogy for this audience and explain why.
5. Write a short explanation that starts with the analogy, then corrects its limits.
6. Add one concrete example or mini-demonstration.
7. Create a check question that reveals whether the learner overextended the analogy.
8. Warn about the most common misleading interpretation.

Do not sacrifice correctness for a catchy comparison. The limits of the analogy are part of the teaching.
```

## Example usage notes
Use this before writing documentation, lectures, or onboarding material. The check question is important because analogies often create false confidence.

## Useful variations
- For executives, emphasize decision implications and tradeoffs.
- For children, use physical actions and visible examples.
- For mathematically sophisticated learners, connect analogy to formal notation quickly.

## Quality checklist
- Analogy mapping is explicit.
- Limitations are taught, not hidden.
- There is a check for overextension.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
