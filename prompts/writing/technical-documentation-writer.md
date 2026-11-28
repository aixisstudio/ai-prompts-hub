# Technical Documentation Writer

## Use case
Turn rough implementation notes into accurate documentation for developers or operators.

## Output you get
A structured documentation draft with prerequisites, procedures, examples, troubleshooting, and verification steps.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[FEATURE]` | The feature, workflow, or system being documented | single sign-on setup with Okta |
| `[USER]` | The documentation reader | backend engineers integrating identity |
| `[NOTES]` | Raw notes, code snippets, or specifications | paste implementation notes |
| `[ENVIRONMENT]` | Versions, platforms, or constraints | Python 3.11, FastAPI, Okta OIDC |
| `[DOC_TYPE]` | Guide, reference, runbook, tutorial, or troubleshooting page | setup guide |

## Prompt

```text
You are a senior technical writer working with an engineer's raw notes.

Feature or workflow: [FEATURE]
Reader: [USER]
Environment and constraints: [ENVIRONMENT]
Document type: [DOC_TYPE]

Raw material:
<notes>
[NOTES]
</notes>

Create documentation with this structure:
1. Overview: what the reader will accomplish and when to use the document.
2. Prerequisites: exact permissions, versions, accounts, and conceptual knowledge required.
3. Concepts: define only the terms needed to perform the task.
4. Procedure: numbered steps with commands or code in fenced blocks where useful.
5. Verification: how the reader proves the setup works.
6. Troubleshooting: symptom, likely cause, and fix in a table.
7. Security or operational notes, if relevant.
8. Open questions: list anything missing from the raw material that must be confirmed.

Rules:
- Do not invent commands, flags, endpoints, or behavior.
- Mark uncertain items with [CONFIRM].
- Keep instructions in the order the reader must execute them.
- Prefer short, testable steps.
```

## Example usage notes
Paste real notes even if messy. The most valuable part is often the [CONFIRM] list, because it reveals documentation gaps before users hit them.

## Useful variations
- For an API reference, add: "Document request, response, errors, authentication, and idempotency."
- For a runbook, add: "Include severity, detection, immediate mitigation, escalation, and rollback."
- For a tutorial, add: "End with a working example and a short explanation of what happened."

## Quality checklist
- Steps are executable in order.
- Verification is separate from setup.
- Unknowns are marked rather than hallucinated.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
