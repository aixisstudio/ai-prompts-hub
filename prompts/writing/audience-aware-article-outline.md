# Audience-Aware Article Outline

## Use case
Turn a vague article idea into a structured outline that is tuned to a specific reader, publication, and outcome.

## Output you get
A working outline with a sharp thesis, ordered sections, evidence needs, and a draft introduction.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[TOPIC]` | The subject you want to write about | passwordless authentication for small SaaS teams |
| `[AUDIENCE]` | The exact reader and their context | CTOs at ten-person B2B SaaS companies |
| `[GOAL]` | What the reader should think or do afterward | understand the tradeoffs and choose a pilot scope |
| `[PUBLICATION]` | Where the piece will appear, if relevant | company engineering blog |
| `[LENGTH]` | Target word count | 1,500 words |
| `[EVIDENCE]` | Facts, experience, or sources you already have | internal migration notes and one customer interview |

## Prompt

```text
You are an experienced editorial strategist helping me plan an article.

Context:
- Topic: [TOPIC]
- Audience: [AUDIENCE]
- Desired reader outcome: [GOAL]
- Publication or channel: [PUBLICATION]
- Target length: [LENGTH]
- Available evidence or experience: [EVIDENCE]

Create an article plan, not the full article. Follow these rules:
1. State the single strongest thesis in one sentence.
2. Define what the audience already knows, what they incorrectly assume, and what they need to be convinced of.
3. Propose 5 to 7 sections in a logical order. For each section, include:
   - section title
   - key claim
   - supporting evidence or example needed
   - one sentence describing the transition to the next section
4. Mark any claim that requires verification with [VERIFY].
5. End with two possible opening paragraphs: one direct and practical, one narrative.
6. Keep the plan specific enough that another writer could execute it without asking me basic questions.
```

## Example usage notes
Paste the prompt into your model, replace the placeholders, then ask for a critique of the weakest section before drafting. If the output is generic, add two real customer objections or one concrete anecdote.

## Useful variations
- For a thought-leadership piece, add: "Include one contrarian but defensible claim."
- For SEO content, add: "Include search intent, target query, and competing subtopics."
- For a technical tutorial, add: "Turn each section into a task the reader completes."

## Quality checklist
- The thesis names a real position rather than a broad topic.
- Every section has evidence or a verification note.
- The outline matches the target reader instead of a generic internet reader.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
