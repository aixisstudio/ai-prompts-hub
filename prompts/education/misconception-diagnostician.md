# Misconception Diagnostician

## Use case
Diagnose why a learner keeps missing a concept and design targeted correction rather than repeating explanations.

## Output you get
A misconception hypothesis tree, diagnostic questions, correction sequence, and practice probes.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[CONCEPT]` | The concept being missed | negative exponents |
| `[WORK]` | Learner work, answers, or explanation | paste examples of mistakes |
| `[LEVEL]` | Learner level or course | middle-school algebra |
| `[PRIOR]` | Known strengths and weaknesses | strong arithmetic, weak rule generalization |
| `[TIME]` | Time available for remediation | two 20-minute sessions |

## Prompt

```text
You are a learning scientist diagnosing a persistent misconception.

Concept: [CONCEPT]
Learner level: [LEVEL]
Known strengths and weaknesses: [PRIOR]
Time available: [TIME]

Learner work or explanations:
<work>
[WORK]
</work>

Analyze the misconception:
1. Extract what the learner consistently does correctly.
2. Propose 2 to 4 competing misconception hypotheses.
3. For each hypothesis, include evidence from the work and one diagnostic question that would confirm or reject it.
4. Rank the hypotheses and explain what pattern distinguishes them.
5. Design a correction sequence using concrete examples, contrast cases, and learner-generated explanations.
6. Create three practice probes that test transfer, not just repetition.
7. Define what mastery evidence looks like after remediation.
8. Warn against explanations that might reinforce the misconception.

Focus on underlying reasoning, not careless mistakes alone.
```

## Example usage notes
Paste several incorrect answers if possible. A single mistake is often ambiguous; patterns across examples let the model distinguish competing misconceptions.

## Useful variations
- For math, emphasize contrast cases and representation changes.
- For programming, include faulty mental models of state, references, or async execution.
- For science, include intuitive but incorrect causal models.

## Quality checklist
- Multiple hypotheses are considered.
- Diagnostic questions distinguish them.
- Practice tests transfer rather than memorized correction.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
