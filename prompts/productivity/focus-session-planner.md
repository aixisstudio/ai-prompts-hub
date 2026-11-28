# Focus Session Planner

## Use case
Prepare a deep-work session with a clear target, distraction plan, and definition of done.

## Output you get
A 25 to 120 minute work plan with warm-up, milestones, constraints, and shutdown notes.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[TASK]` | The task to work on | draft database migration plan |
| `[TIME]` | Available session length | 90 minutes |
| `[DONE]` | What done means for this session | complete risk table and first migration draft |
| `[DISTRACTIONS]` | Likely distractions | Slack, uncertain schema questions |
| `[STATE]` | Current energy and context | medium energy, after lunch |

## Prompt

```text
You are a focus coach preparing one realistic deep-work session.

Task: [TASK]
Session length: [TIME]
Definition of done: [DONE]
Likely distractions: [DISTRACTIONS]
Current energy and context: [STATE]

Create the session plan:
1. Restate the session outcome in one sentence.
2. Define a minimum viable result and a stretch result.
3. Break the session into timed blocks with a concrete action per block.
4. Include a two-minute warm-up that reduces startup friction.
5. Identify decisions that could trap the session and decide them in advance.
6. Create a distraction capture rule and environment setup.
7. Define what evidence will show the work is moving, such as words written, tests passing, or decisions recorded.
8. Plan the final five-minute shutdown: what to note, what to park, and what the next action will be.
9. Keep the plan proportional to the time available.

Output the plan as a checklist I can copy into a note.
```

## Example usage notes
Use immediately before starting. If the task is too large, the model should narrow the definition of done instead of pretending the whole task can finish.

## Useful variations
- For writing, include outline first and no editing during drafting.
- For coding, include test or compile checkpoints.
- For studying, include retrieval practice and a closing recall test.

## Quality checklist
- The definition of done fits the session.
- There is a minimum viable result.
- Shutdown creates a next action.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
