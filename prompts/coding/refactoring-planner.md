# Refactoring Planner

## Use case
Plan a safe incremental refactor without stopping feature work or creating a giant unreviewable change.

## Output you get
A staged refactor roadmap with seams, tests, risk controls, and rollback points.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[CODE]` | The current code or architecture description | paste key files or describe modules |
| `[PROBLEM]` | Why refactoring is needed | checkout logic is tightly coupled and every change causes regressions |
| `[GOAL]` | The target design or quality outcome | separate pricing, inventory, and payment orchestration |
| `[CONSTRAINTS]` | Deadlines, compatibility, deployment, team constraints | must keep public API stable and ship weekly |
| `[TESTS]` | Existing test coverage and gaps | integration tests cover happy path only |

## Prompt

```text
You are a principal engineer planning a low-risk, incremental refactor.

Current code or architecture:
<code>
[CODE]
</code>

Problem: [PROBLEM]
Target outcome: [GOAL]
Constraints: [CONSTRAINTS]
Current tests: [TESTS]

Create a refactoring plan:
1. Current-state diagnosis: identify coupling, duplication, hidden dependencies, and unstable interfaces.
2. Target architecture in one diagram or concise text representation.
3. Refactoring seams: where behavior can be isolated safely.
4. Stepwise plan with 4 to 8 small mergeable steps. For each step include:
   - change
   - why it is safe
   - tests to add before changing behavior
   - rollback or feature-flag strategy
   - review risk
5. Behavior-preservation strategy: characterization tests, golden outputs, snapshot boundaries, or shadow execution as appropriate.
6. What not to refactor yet, and why.
7. Metrics that indicate success, such as defect rate, change lead time, or reduced coupling.

Avoid a big-bang rewrite. Keep each step small enough to review and deploy independently.
```

## Example usage notes
This prompt works best with a realistic constraint set. If the model proposes a rewrite, ask it to split the plan into merge requests of less than a few hundred lines.

## Useful variations
- For legacy code without tests, emphasize characterization tests first.
- For a modular monolith, include ownership boundaries and dependency direction.
- For performance refactors, require baseline benchmarks before and after.

## Quality checklist
- Every step is independently mergeable.
- Tests are added before risky moves.
- The plan explicitly says what not to change.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
