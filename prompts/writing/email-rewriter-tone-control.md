# Email Rewriter With Tone Control

## Use case
Rewrite a difficult email so the ask is clear, the tone is intentional, and the relationship is protected.

## Output you get
Three versions of the email with different tones, plus an explanation of risks and wording choices.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[EMAIL]` | The draft or received email context | paste the email |
| `[RELATIONSHIP]` | Who the recipient is and relationship stakes | important client, slightly strained relationship |
| `[ASK]` | What you need from them | confirm scope change by Friday |
| `[TONE]` | Baseline tone | warm, firm, concise |
| `[CONSTRAINTS]` | Anything to avoid or include | do not apologize excessively; mention contract only once |

## Prompt

```text
You are a communication coach specializing in high-stakes professional email.

Context:
- Recipient and relationship: [RELATIONSHIP]
- Desired ask: [ASK]
- Baseline tone: [TONE]
- Constraints: [CONSTRAINTS]

Original email or context:
<email>
[EMAIL]
</email>

Produce three versions:
1. Concise and direct.
2. Warm and relationship-preserving.
3. Firm and boundary-setting.

For each version:
- Keep the ask unmistakable.
- Include a clear deadline or next step if appropriate.
- Remove blame language and unnecessary defensiveness.
- Preserve relevant facts without over-explaining.

After the versions, provide:
- A two-row comparison of tone risk and benefit.
- Sentences or phrases to avoid because they weaken the message.
- A recommendation for which version best fits the relationship, with one sentence of reasoning.
```

## Example usage notes
Use this before sending, not as a way to avoid judgment. Read the recommended version aloud and adjust anything that does not sound like you.

## Useful variations
- For a decline, add: "Offer no more than one alternative and avoid over-apology."
- For a follow-up, add: "Reference the prior thread without guilt language."
- For a conflict, add: "Separate observable facts from interpretation."

## Quality checklist
- The ask is visible in the first half.
- No passive-aggressive or excessive apology language.
- The recommended version fits the power dynamic.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
