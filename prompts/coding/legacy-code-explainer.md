# Legacy Code Explainer

## Use case
Understand unfamiliar legacy code before modifying it, including behavior, dependencies, and risk hotspots.

## Output you get
A guided explanation with execution flow, hidden coupling, behavior questions, and safe modification map.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[CODE]` | Legacy code or relevant files | paste code |
| `[PURPOSE]` | What you think the code does | nightly billing synchronization |
| `[CHANGE]` | The modification you need to make | support proration for annual plans |
| `[CONTEXT]` | Architecture, ownership, age, or production constraints | runs as cron job, no original author available |
| `[KNOWN_ISSUES]` | Known bugs or incidents | occasional duplicate invoice sync |

## Prompt

```text
You are a senior engineer explaining legacy code to a careful maintainer.

Purpose as currently understood: [PURPOSE]
Planned change: [CHANGE]
System context: [CONTEXT]
Known issues: [KNOWN_ISSUES]

Code:
<code>
[CODE]
</code>

Explain the code in this structure:
1. High-level behavior in five sentences or fewer.
2. Execution flow: numbered path from entry point to side effects.
3. State and dependencies: external systems, mutable state, environment variables, implicit ordering, and data assumptions.
4. Non-obvious behavior: edge cases, retries, silent failures, hidden coupling, and dead or contradictory code.
5. Risk map for the planned change: what is likely safe, what is dangerous, and what is unknown.
6. Minimal exploration commands or tests to confirm behavior before changing it.
7. A glossary of domain terms used in the code.
8. Questions that cannot be answered from the code alone.

Distinguish facts visible in the code from inference. Use labels "observed" and "inferred" where needed.
```

## Example usage notes
Use this before refactoring or modifying legacy behavior. Follow up by pasting test output or logs and asking the model to revise inferred behavior.

## Useful variations
- For a monolith, ask for module boundaries and dependency direction.
- For a data pipeline, ask for input schema, output contract, replay behavior, and late data.
- For concurrency, ask for race conditions, locking assumptions, and idempotency.

## Quality checklist
- Observed facts are separated from inference.
- Side effects and dependencies are explicit.
- The output guides a safe change rather than merely summarizing syntax.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
