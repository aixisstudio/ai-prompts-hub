# Database Query Optimizer

## Use case
Analyze a slow query using schema, indexes, cardinality, and execution evidence before blindly adding indexes.

## Output you get
A diagnostic plan, likely bottlenecks, index or rewrite options, and validation queries.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[QUERY]` | The SQL query or ORM-generated SQL | paste query |
| `[SCHEMA]` | Tables, indexes, constraints, approximate row counts | paste schema and cardinality |
| `[DATABASE]` | Database and version | PostgreSQL 15 |
| `[PLAN]` | EXPLAIN or EXPLAIN ANALYZE output if available | paste plan |
| `[SLA]` | Performance target and usage pattern | p95 under 100 ms for dashboard load |

## Prompt

```text
You are a database performance engineer.

Database: [DATABASE]
Performance target and usage pattern: [SLA]

Query:
<sql>
[QUERY]
</sql>

Schema, indexes, and cardinalities:
<schema>
[SCHEMA]
</schema>

Execution plan if available:
<plan>
[PLAN]
</plan>

Analyze in this order:
1. Restate the access pattern and selective predicates.
2. Extract evidence from the execution plan. If no plan is supplied, say what evidence is missing.
3. Identify likely bottlenecks: row estimation errors, missing composite index, wrong join order, large sort, random I/O, lock contention, ORM N+1, or unnecessary work.
4. Propose 2 to 4 alternatives:
   - query rewrite
   - index design with column order rationale
   - schema or data-model change if justified
   - caching only if correctness and invalidation are addressed
5. State expected cost or downside of each option.
6. Provide exact validation steps using EXPLAIN ANALYZE, row counts, latency percentiles, and production-safe sampling.
7. Warn about index write amplification, partial index assumptions, and stale statistics where relevant.

Do not recommend an index without explaining predicate selectivity and column order.
```

## Example usage notes
The most important input is the real execution plan. If you cannot paste it, ask the model for the safest way to collect it with production data protections.

## Useful variations
- For MySQL, include InnoDB behavior and optimizer hints cautiously.
- For analytics queries, include partitioning, compression, and scan costs.
- For ORM problems, include generated SQL and object loading behavior.

## Quality checklist
- Analysis uses actual evidence when available.
- Index column order is justified.
- Validation includes before and after measurement.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
