# Inbox Response Triage

## Use case
Prioritize email or message replies by commitment, urgency, relationship, and cost of delay.

## Output you get
A triage list with suggested response type, timing, and draft snippets for high-priority messages.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[MESSAGES]` | Message summaries or pasted inbox items | paste messages or summaries |
| `[ROLE]` | Your role and responsibilities | head of customer success |
| `[TIME]` | Time available for responses | 45 minutes |
| `[PRIORITIES]` | Current priorities | retention issues and renewal risk |
| `[RISK]` | What happens if a reply is delayed | customer escalation or blocked team |

## Prompt

```text
You are an executive assistant helping triage a message backlog without creating false urgency.

Role: [ROLE]
Time available: [TIME]
Current priorities: [PRIORITIES]
Cost of delay: [RISK]

Messages:
<messages>
[MESSAGES]
</messages>

For each message or grouped thread:
1. Identify the actual request or decision needed.
2. Classify response type: answer now, schedule, delegate, ask clarification, decline, archive, or convert to task.
3. Assign urgency based on explicit deadline, dependency, relationship, and downside of delay.
4. Estimate response effort as minutes.
5. Produce a triage table ordered by priority.
6. Draft concise replies for the top three items that need response now.
7. Identify messages that look urgent but are not important.
8. List commitments that must enter a task system rather than remain in the inbox.

Do not invent facts when drafting replies. Use placeholders for unknown details.
```

## Example usage notes
Redact sensitive content before pasting if needed. The goal is not to answer everything; it is to identify what deserves attention and what needs a different workflow.

## Useful variations
- For sales inboxes, add qualification and next-step clarity.
- For support escalations, add severity and customer commitments.
- For recruiting, add candidate experience and timing sensitivity.

## Quality checklist
- Every item has a response type.
- Time available constrains the plan.
- Drafts do not invent missing facts.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
