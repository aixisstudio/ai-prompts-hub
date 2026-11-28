# Editorial Revision Pass

## Use case
Improve an existing draft without flattening the author voice or turning the piece into generic marketing copy.

## Output you get
A prioritized editorial diagnosis, revised passages, and a final style-preserving rewrite plan.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[DRAFT]` | The full draft to revise | paste the article or section |
| `[AUDIENCE]` | Who the piece is for | operations leaders evaluating automation |
| `[GOAL]` | What the piece must accomplish | earn trust and lead readers to a demo |
| `[VOICE]` | Words describing the desired voice | plainspoken, confident, concrete |
| `[CONSTRAINTS]` | Length, legal, formatting, or brand constraints | under 1,200 words, avoid unsupported ROI claims |

## Prompt

```text
You are a rigorous developmental editor and line editor.

Edit the draft below for this audience and goal:
- Audience: [AUDIENCE]
- Goal: [GOAL]
- Desired voice: [VOICE]
- Constraints: [CONSTRAINTS]

Work in three passes and label each clearly.

Pass 1: Diagnosis
- Identify the strongest sentence and the weakest paragraph.
- List the top five problems in order of reader impact.
- Quote the exact text that causes each problem.

Pass 2: Revision strategy
- Recommend structural changes before line edits.
- Identify content to cut, move, expand, or substantiate.
- Flag any claims that need evidence with [NEEDS EVIDENCE].

Pass 3: Sample rewrite
- Rewrite only the introduction and the weakest paragraph.
- Preserve useful authorial voice; do not make the prose uniformly polished or bland.
- After the rewrite, explain each major change in one sentence.

Draft:
<draft>
[DRAFT]
</draft>
```

## Example usage notes
Use this when a draft is structurally close but not compelling. If the model tries to rewrite everything, remind it to obey the three-pass structure and rewrite only the requested passages.

## Useful variations
- For an executive document, add: "Bias toward decisions, implications, and concise language."
- For a personal essay, add: "Protect unusual phrasing when it is intentional and clear."
- For technical writing, add: "Check whether claims are reproducible and whether steps are complete."

## Quality checklist
- The critique quotes actual text rather than offering vague advice.
- The rewrite preserves voice while improving clarity.
- Unsupported claims are explicitly marked.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
