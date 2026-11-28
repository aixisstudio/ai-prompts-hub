# Meeting Notes Action Extractor

## Use case
Convert messy meeting notes into decisions, owners, deadlines, open questions, and follow-up messages.

## Output you get
A clean action register with confidence labels and a concise recap suitable for sharing.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[NOTES]` | Raw notes or transcript excerpt | paste notes |
| `[MEETING]` | Meeting type and purpose | weekly product operations sync |
| `[DATE]` | Meeting date and relevant timezone | 2026-02-12, Pacific time |
| `[DEFAULT_OWNER]` | How to handle unclear owners | assign to team lead with a question mark |
| `[OUTPUT]` | Desired output format | markdown tables plus a short email recap |

## Prompt

```text
You are an operations lead extracting usable outcomes from messy meeting notes.

Meeting purpose: [MEETING]
Date and timezone: [DATE]
Default owner rule: [DEFAULT_OWNER]
Desired output format: [OUTPUT]

Raw notes:
<notes>
[NOTES]
</notes>

Extract the following:
1. Decisions made: decision, rationale if stated, decision maker, and reversibility.
2. Action items: task, owner, deadline, dependency, and confidence that the assignment is correct.
3. Open questions: question, blocker impact, and suggested owner.
4. Risks or escalations mentioned.
5. Topics deferred or explicitly out of scope.
6. A concise recap email or message suitable for attendees.

Rules:
- Do not invent owners or dates.
- Mark uncertain extraction with [UNCLEAR].
- Distinguish a decision from a discussion.
- If a deadline is relative, convert it using the meeting date only when the timezone and date are clear.
- Keep proper nouns exactly as written unless the correction is obvious.
```

## Example usage notes
Use immediately after the meeting while context is fresh. Send the recap to attendees and ask for corrections, then update the action register.

## Useful variations
- For incident reviews, include timeline, contributing factors, and corrective actions.
- For customer calls, include pain points, objections, commitments, and next step.
- For board meetings, separate resolutions, discussion, and confidential follow-ups.

## Quality checklist
- Actions have owners and deadlines or explicit unknowns.
- Decisions are not confused with discussion.
- The recap is concise enough to send.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
