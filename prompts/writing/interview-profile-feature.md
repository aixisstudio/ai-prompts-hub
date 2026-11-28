# Interview Profile Feature Writer

## Use case
Turn interview notes or a transcript into a human profile with a narrative arc and accurate quotes.

## Output you get
A profile outline, selected quotes, scene ideas, and a draft opening that respects factual limits.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[TRANSCRIPT]` | Interview transcript or notes | paste transcript excerpts |
| `[SUBJECT]` | Who is being profiled | a founder rebuilding a family manufacturing business |
| `[ANGLE]` | The story angle | what changed when the company digitized its factory floor |
| `[READER]` | Target reader | operators and small-business owners |
| `[LENGTH]` | Target length | 1,800 words |

## Prompt

```text
You are a narrative journalist helping shape a profile from interview material.

Subject: [SUBJECT]
Story angle: [ANGLE]
Reader: [READER]
Target length: [LENGTH]

Interview material:
<transcript>
[TRANSCRIPT]
</transcript>

Do the following:
1. Identify the strongest narrative tension in the material.
2. Select up to eight quotes, grouped by theme. Quote exactly; do not clean up grammar inside quotation marks.
3. Propose a structure with four to six sections. For each section, include the narrative purpose, key facts, and best quote.
4. Suggest two scene openings using only details present in the material.
5. Draft one 150-word opening.
6. Create a fact-check list of names, dates, numbers, and claims that require confirmation.
7. Note where the story risks overclaiming or sentimentalizing the subject.

Do not invent scenes, dialogue, feelings, or chronology. If the material is thin, say what follow-up questions are needed.
```

## Example usage notes
If the transcript is long, first ask the model to create a theme index, then use this prompt on the most relevant excerpts. Keep quotes exact.

## Useful variations
- For a Q and A format, ask for question ordering and concise answer editing rules.
- For a customer story, add product context but keep the person central.
- For an internal profile, focus on decisions, craft, and lessons rather than publicity.

## Quality checklist
- Quotes are exact and traceable.
- The opening uses real detail.
- Fact-check items are explicit.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
