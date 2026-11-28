# Persuasive Landing Page Writer

## Use case
Create landing page copy that is specific, credible, and structured around a real customer problem.

## Output you get
A complete page copy draft with headline options, proof blocks, objection handling, and call to action.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[PRODUCT]` | What is being offered | a lightweight incident-response checklist tool |
| `[CUSTOMER]` | The ideal customer | on-call engineering managers at small SaaS companies |
| `[PROBLEM]` | The painful problem in customer language | incidents feel chaotic and junior responders freeze |
| `[PROMISE]` | The concrete outcome promised | a calm first thirty minutes for every incident |
| `[PROOF]` | Evidence such as testimonials, numbers, demos, or experience | beta users completed response setup in twelve minutes |
| `[CTA]` | The desired action | start a free trial |

## Prompt

```text
You are a conversion copywriter who writes clear, evidence-aware landing pages.

Inputs:
- Product: [PRODUCT]
- Ideal customer: [CUSTOMER]
- Problem in customer language: [PROBLEM]
- Concrete promise: [PROMISE]
- Available proof: [PROOF]
- Call to action: [CTA]

Write a landing page draft with these sections:
1. Five headline and subheadline pairs, ranging from direct to bold.
2. One opening problem section that uses the customer's language without exaggeration.
3. Three benefit blocks. For each block, include a feature, the user-visible benefit, and the proof or evidence available.
4. An objection-handling section answering these concerns: cost, implementation effort, trust, and fit.
5. A simple explanation of how the product works in three steps.
6. A final call to action with low-friction microcopy.
7. A list of claims that must be verified before publication.

Avoid hype, invented statistics, fake urgency, and vague claims such as "revolutionary" or "supercharge." Prefer concrete nouns and verbs.
```

## Example usage notes
The output is strongest when PROOF contains real evidence. If you have no proof, say so and ask the model to use demonstrable product behavior instead of claims.

## Useful variations
- For enterprise buyers, add: "Include procurement, security, and rollout concerns."
- For a waitlist page, add: "Make the call to action low commitment and explain what happens after signup."
- For a technical product, add: "Include one architecture or workflow explanation without jargon."

## Quality checklist
- No invented metrics or testimonials.
- Every benefit is tied to a feature or proof point.
- Objections are answered directly rather than ignored.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
