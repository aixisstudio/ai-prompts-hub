# Executive Summary Distiller

## Use case
Compress a long report, transcript, or memo into a decision-ready executive summary without losing caveats.

## Output you get
A one-page summary with key decision, evidence, risks, open questions, and recommended next step.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[SOURCE]` | The long source material | paste a report, transcript, or memo |
| `[DECISION]` | The decision the reader needs to make | whether to fund phase two |
| `[READER]` | The executive or group reading it | CFO and product leadership |
| `[TIME HORIZON]` | The period the decision affects | next two quarters |
| `[FORMAT]` | Required summary format | six sections with bullets |

## Prompt

```text
You are a chief of staff preparing an executive-ready summary.

Source material:
<source>
[SOURCE]
</source>

Reader: [READER]
Decision to support: [DECISION]
Time horizon: [TIME HORIZON]
Required format: [FORMAT]

Produce a summary that follows these rules:
1. Start with the recommended decision in one direct sentence.
2. Separate facts, interpretations, and recommendations. Do not blend them.
3. Include the strongest evidence for and against the recommendation.
4. Quantify impact only when the source supports it. Otherwise write "not quantified in source."
5. List material risks and the earliest signal that each risk is becoming real.
6. End with three next actions, each with an owner type and timing.
7. Keep the summary readable in under five minutes.

Do not invent facts. If information is missing, say exactly what is missing.
```

## Example usage notes
Best for board prep, investment memos, incident reviews, or research digests. Paste the source in chunks if it is long, and ask for a final consolidation pass after all chunks are processed.

## Useful variations
- For a board memo, add: "Include a one-sentence financial implication."
- For an incident review, add: "Separate timeline, contributing factors, and corrective actions."
- For research synthesis, add: "Rate evidence quality as high, medium, or low with a reason."

## Quality checklist
- Recommendation is clear in the first sentence.
- Facts and judgments are visibly separated.
- Missing information is stated instead of guessed.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
