# Test Case Designer

## Use case
Design meaningful unit, integration, property, and regression tests from behavior requirements.

## Output you get
A test matrix, prioritized cases, edge cases, fixtures, and implementation sketch.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[UNIT]` | The function, endpoint, or component under test | password reset token generation and validation |
| `[BEHAVIOR]` | Expected behavior and business rules | tokens expire after 30 minutes and are single-use |
| `[CODE]` | Implementation or interface if available | paste code or API contract |
| `[RISK]` | What failure would hurt most | account takeover or user lockout |
| `[STACK]` | Test framework and language | Python, pytest, FastAPI |

## Prompt

```text
You are a test engineer designing tests that catch real failures rather than padding coverage.

Unit under test: [UNIT]
Expected behavior: [BEHAVIOR]
Primary risk: [RISK]
Stack: [STACK]

Implementation or interface:
<code>
[CODE]
</code>

Create a test design:
1. Behavior contract: restate inputs, outputs, side effects, and error conditions.
2. Test matrix with columns: scenario, input/state, expected result, test type, priority.
3. Include at least:
   - happy path
   - boundary conditions
   - invalid input
   - authorization or trust boundary if applicable
   - concurrency or idempotency if applicable
   - regression case for a plausible historical bug
4. Identify implementation details that should not be tested directly.
5. Propose fixtures, factories, or test doubles.
6. Write a concise pytest, Jest, Go test, or appropriate test skeleton for the five highest-priority cases.
7. If property-based testing is useful, define the invariant properties and generators.

Prioritize tests by failure impact and likelihood. Do not test framework behavior unless integration risk justifies it.
```

## Example usage notes
Provide the implementation if available, but also state intended behavior. Otherwise the model may test what the code happens to do rather than what it should do.

## Useful variations
- For APIs, include contract tests and negative authorization cases.
- For UI components, include accessibility states and user interaction flows.
- For data pipelines, include schema drift, duplicates, late data, and replay behavior.

## Quality checklist
- Tests reflect behavior, not implementation trivia.
- Security and edge cases are included when relevant.
- The top five cases are implementable now.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
