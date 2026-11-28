# API Design Reviewer

## Use case
Evaluate an API design for usability, consistency, backwards compatibility, and operational clarity.

## Output you get
A structured review of endpoints, schemas, errors, versioning, pagination, idempotency, and security.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[API_SPEC]` | OpenAPI spec, endpoint list, or proposal | paste spec or route definitions |
| `[CONSUMERS]` | Who will consume the API | internal web app, mobile clients, partner integrations |
| `[DOMAIN]` | Business domain and critical operations | subscription billing and plan changes |
| `[SCALE]` | Expected usage and data sizes | 100k users, list endpoints may return thousands |
| `[COMPATIBILITY]` | Compatibility requirements | mobile clients cannot force upgrade for six months |

## Prompt

```text
You are an API architect reviewing a design before implementation.

API design:
<spec>
[API_SPEC]
</spec>

Consumers: [CONSUMERS]
Domain: [DOMAIN]
Scale: [SCALE]
Compatibility constraints: [COMPATIBILITY]

Review the API across these dimensions:
1. Resource modeling: names, nouns versus actions, ownership, lifecycle.
2. Endpoint design: methods, paths, idempotency, batch behavior, partial success.
3. Schemas: required fields, nullability, enums, time formats, units, extensibility.
4. Errors: status codes, machine-readable error codes, retry safety, sensitive information leakage.
5. Pagination, filtering, sorting, and consistency under concurrent writes.
6. Security: authentication, authorization scope, tenant isolation, rate limiting.
7. Compatibility: what can evolve without breaking clients and what cannot.
8. Observability: request IDs, audit events, metrics, and debugging context.

Output:
- A severity-ranked findings table.
- Concrete recommended design changes.
- One revised endpoint or schema example.
- Questions that must be answered before implementation.
```

## Example usage notes
Include examples of real payloads. API reviews are much stronger when the model can see awkward nesting, ambiguous null semantics, or inconsistent naming.

## Useful variations
- For GraphQL, review schema evolution, nullability, N+1 risk, and operation cost.
- For event-driven APIs, review ordering, replay, idempotency, schema registry, and dead letters.
- For public partner APIs, add documentation, deprecation, and support burden.

## Quality checklist
- Review considers consumer impact.
- Compatibility is explicit.
- Errors and pagination are not treated as afterthoughts.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
