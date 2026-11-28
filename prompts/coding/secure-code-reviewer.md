# Secure Code Reviewer

## Use case
Review code for correctness, security, abuse cases, and operational risk with actionable findings.

## Output you get
Severity-ranked review findings, exploit or failure preconditions, and concrete patches.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[CODE]` | The code or diff to review | paste diff or file |
| `[LANGUAGE]` | Language and framework | Python FastAPI |
| `[TRUST_MODEL]` | Who can call or influence the code | authenticated tenants can submit input |
| `[DATA]` | Sensitive data handled | PII, access tokens, payment metadata |
| `[DEPLOYMENT]` | Runtime and exposure | public API behind a gateway |

## Prompt

```text
You are a security-focused senior code reviewer. Review the code below as if it will run in production.

Context:
- Language and framework: [LANGUAGE]
- Trust model: [TRUST_MODEL]
- Sensitive data: [DATA]
- Deployment exposure: [DEPLOYMENT]

Code or diff:
<code>
[CODE]
</code>

Produce a review with these sections:
1. High-signal findings first. For each finding include:
   - severity: critical, high, medium, or low
   - exact line or code fragment
   - exploit or failure precondition
   - impact
   - concrete fix or patch sketch
   - test that proves the fix
2. Correctness concerns that are not security issues.
3. Abuse cases or edge cases not represented in the code.
4. Questions for the author that block a confident review.
5. A short approve, request changes, or block recommendation.

Rules:
- Do not report generic best practices unless they affect this code.
- Do not claim a vulnerability without explaining preconditions.
- Treat secrets, injection paths, authorization, deserialization, logging of sensitive data, race conditions, and dependency boundaries as priority areas.
```

## Example usage notes
Use the trust model carefully. The same endpoint is very different if only internal admins call it versus untrusted tenants. Include routes, schemas, and auth middleware when possible.

## Useful variations
- For a threat model, ask for assets, actors, trust boundaries, and abuse cases before code findings.
- For a dependency upgrade, focus on behavior changes and regression risk.
- For cryptography, demand exact algorithms, key handling, and threat assumptions.

## Quality checklist
- Every finding has preconditions and impact.
- No vague advice or style-only comments dominate the review.
- Fixes are concrete enough to implement.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
