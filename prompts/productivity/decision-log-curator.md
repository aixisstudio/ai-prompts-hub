# Decision Log Curator

## Use case
Turn scattered decisions into a searchable decision log with context, owner, reversibility, and revisit triggers.

## Output you get
A standardized decision record and a lightweight process for maintaining it.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[DECISIONS]` | Messy list of decisions or discussion notes | paste notes |
| `[TEAM]` | Team or organization scope | platform engineering |
| `[CADENCE]` | How often decisions are reviewed | monthly staff meeting |
| `[TOOL]` | Where the log will live | GitHub markdown, Notion, or shared doc |
| `[STAKES]` | Typical decision stakes | architecture and vendor choices with multi-quarter impact |

## Prompt

```text
You are creating a decision log that future teammates will actually use.

Team scope: [TEAM]
Review cadence: [CADENCE]
Storage tool: [TOOL]
Typical stakes: [STAKES]

Messy decision material:
<decisions>
[DECISIONS]
</decisions>

Do the following:
1. Convert each clear decision into a record with:
   - decision title
   - date if known
   - status
   - decision owner
   - context
   - options considered
   - decision and rationale
   - reversibility
   - consequences or follow-ups
   - revisit trigger
2. Mark uncertain or missing fields with [UNKNOWN].
3. Separate true decisions from preferences, meeting notes, and action items.
4. Recommend a concise naming convention and status taxonomy.
5. Propose a lightweight maintenance workflow that fits the cadence.
6. Show one filled-in example record based on the supplied material.
7. Explain what should not go into the decision log.

Keep records short. A useful imperfect log beats a comprehensive log nobody updates.
```

## Example usage notes
Use quarterly to reconstruct why choices were made. The revisit trigger matters because it turns the log from archaeology into an operating tool.

## Useful variations
- For architecture decisions, use ADR-style fields and link to implementation.
- For product decisions, include metric target and customer evidence.
- For policy decisions, include owner, effective date, and exception process.

## Quality checklist
- Every record has owner and revisit trigger.
- Unclear fields are marked.
- The process is lightweight enough to maintain.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
