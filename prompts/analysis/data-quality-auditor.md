# Data Quality Auditor

## Use case
Assess a dataset or table documentation for quality risks before analysis or machine learning.

## Output you get
A prioritized data-quality report with checks, failure impact, remediation, and monitoring queries.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[DATASET]` | Schema, sample rows, or data dictionary | paste schema and sample rows |
| `[USE]` | How the data will be used | churn model training and monthly reporting |
| `[SOURCE_SYSTEM]` | Where data comes from | product events streamed through a third-party collector |
| `[KEYS]` | Expected keys and joins | user_id joins to users.id, event timestamps in UTC |
| `[QUALITY_RULES]` | Known expectations or business rules | trial_start cannot be after subscription_end |

## Prompt

```text
You are a data quality engineer auditing a dataset before downstream use.

Intended use: [USE]
Source system: [SOURCE_SYSTEM]
Expected keys and joins: [KEYS]
Business rules: [QUALITY_RULES]

Dataset documentation, schema, and samples:
<dataset>
[DATASET]
</dataset>

Create a data-quality audit:
1. Dataset summary: entities, grain, time range, update cadence, and known lineage.
2. Risk register with severity. Cover:
   - missingness
   - duplicates
   - uniqueness and key integrity
   - invalid categories or units
   - timestamp and timezone issues
   - distribution shifts or outliers
   - schema drift
   - join fanout or loss
   - privacy or sensitive-field concerns
3. For each risk, include a concrete validation query or test.
4. Explain how the risk could corrupt the intended use.
5. Recommend remediation in order: stop bad ingestion, repair historical data, adjust downstream logic, or document limitation.
6. Propose ongoing monitoring with threshold and owner type.
7. State what cannot be assessed from the supplied information.

Use SQL or Python pseudocode where useful. Do not assume data looks clean just because sample rows do.
```

## Example usage notes
Include row counts and time ranges if you have them. The prompt intentionally asks for failure impact, which prevents the output from becoming a generic data-quality checklist.

## Useful variations
- For ML training data, add label leakage, train-test contamination, and label delay.
- For financial reporting, add reconciliation, immutable audit trails, and rounding rules.
- For event data, add client clock skew, event loss, deduplication, and ordering.

## Quality checklist
- Every risk has a validation query or test.
- Impact is tied to the intended use.
- Monitoring includes thresholds and ownership.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
