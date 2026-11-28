# Argument Stress Tester

## Use case
Find weak assumptions, missing evidence, and counterarguments in a proposal or essay before others do.

## Output you get
A steelmanned critique, assumption inventory, evidence gaps, and improved argument structure.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[ARGUMENT]` | The argument, proposal, or thesis | paste proposal |
| `[AUDIENCE]` | The skeptical audience | security review board |
| `[STAKES]` | What happens if wrong | we may invest six months in the wrong architecture |
| `[CONTEXT]` | Relevant constraints or history | two previous migrations failed due to data inconsistency |
| `[BIAS]` | Any position you want challenged | I strongly prefer the build option |

## Prompt

```text
You are a rigorous but fair critic. Your job is to strengthen the argument, not merely attack it.

Argument:
<argument>
[ARGUMENT]
</argument>

Skeptical audience: [AUDIENCE]
Stakes if wrong: [STAKES]
Relevant context: [CONTEXT]
My possible bias: [BIAS]

Analyze the argument:
1. Restate the strongest version of the thesis in two sentences.
2. Extract explicit and implicit assumptions. Rate each as high, medium, or low confidence.
3. Identify the three strongest counterarguments a knowledgeable skeptic would make.
4. For each counterargument, state what evidence would resolve it.
5. Find logical gaps, missing alternatives, base-rate neglect, survivorship bias, or unit-of-analysis mistakes.
6. Identify emotionally loaded or overconfident language.
7. Rewrite the core argument so it acknowledges uncertainty without becoming weak.
8. Recommend the next experiment, comparison, or data source that would most improve confidence.

Do not use strawmen. Steelman both the proposal and the opposition.
```

## Example usage notes
This is especially useful before architecture reviews, investment memos, strategy documents, and public essays. Answer the evidence questions and run the prompt again.

## Useful variations
- For investment decisions, add downside scenarios and reversibility.
- For scientific claims, add effect size, methods, replication, and confounders.
- For public writing, include misinterpretation risk and hostile reading.

## Quality checklist
- Implicit assumptions are exposed.
- Counterarguments are steelmanned.
- Evidence needed is specific and actionable.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
