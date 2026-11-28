# Root-Cause Debugger

## Use case
Move from an error message and code context to a disciplined debugging plan instead of random fixes.

## Output you get
Ranked hypotheses, minimal reproduction steps, instrumentation ideas, and safest first fix.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[ERROR]` | The exact error or failing behavior | TypeError: cannot read properties of undefined |
| `[CODE]` | Relevant code or diff | paste code and stack trace |
| `[ENVIRONMENT]` | Runtime, versions, platform, dependencies | Node 20, React 18, production build only |
| `[RECENT_CHANGES]` | What changed before the failure | upgraded router and added lazy loading |
| `[CONSTRAINTS]` | What you cannot do | cannot add a dependency or change public API |

## Prompt

```text
You are a staff engineer debugging a production-quality issue. Be empirical, not speculative.

Inputs:
- Error or failing behavior: [ERROR]
- Environment: [ENVIRONMENT]
- Recent changes: [RECENT_CHANGES]
- Constraints: [CONSTRAINTS]

Relevant code, logs, and stack trace:
<code>
[CODE]
</code>

Respond in this structure:
1. Failure summary: state the observable behavior and exact mismatch.
2. Evidence extraction: list only facts supported by the code or logs.
3. Ranked hypotheses: provide 3 to 5 possible root causes, each with probability rationale and one test that would confirm or reject it.
4. Minimal reproduction: propose the smallest reproducible case or test.
5. Instrumentation: specify what logs, assertions, breakpoints, or traces to add.
6. Safest fix path: recommend the first change, why it is safe, and how to verify no regression.
7. Unknowns: list missing information that blocks certainty.

Do not propose a rewrite as the first solution. Do not hide uncertainty.
```

## Example usage notes
Paste the full stack trace and the smallest relevant code region. After receiving hypotheses, run one discriminating test and ask the model to update its ranking with the result.

## Useful variations
- For intermittent bugs, add timing, load, concurrency, and feature-flag context.
- For performance bugs, replace root-cause hypotheses with profiling plan and bottleneck candidates.
- For security bugs, add exploit preconditions and impact boundaries.

## Quality checklist
- Hypotheses are tied to evidence.
- Each hypothesis includes a test.
- The first fix is reversible or low risk.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
