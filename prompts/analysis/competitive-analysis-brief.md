# Competitive Analysis Brief

## Use case
Compare competitors or alternatives using customer-relevant criteria instead of feature-checkbox theater.

## Output you get
A positioning brief with segments, switching triggers, differentiation, gaps, and evidence needs.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[PRODUCT]` | Your product or offering | self-hosted analytics for regulated companies |
| `[COMPETITORS]` | Competitors or alternatives | Vendor X, Vendor Y, spreadsheets, doing nothing |
| `[CUSTOMER]` | Target customer segment | data teams in healthcare and finance |
| `[BASIS]` | Known facts, public notes, or customer comments | paste notes or summaries |
| `[DECISION]` | How the analysis will be used | positioning update and sales enablement |

## Prompt

```text
You are a product marketer and strategy analyst creating a competitive brief.

Our product: [PRODUCT]
Competitors or alternatives: [COMPETITORS]
Target customer: [CUSTOMER]
Use of analysis: [DECISION]

Known material:
<evidence>
[BASIS]
</evidence>

Create the brief:
1. Customer jobs and buying triggers: what causes the customer to look for a solution.
2. Competitive set, including indirect alternatives such as manual process or doing nothing.
3. Comparison table with dimensions that matter to the customer, not every feature available.
4. For each competitor: likely strengths, weaknesses, best-fit customer, and switching cost.
5. Positioning map using two meaningful axes, with justification for each placement.
6. Differentiated claims we can credibly make, each tied to evidence.
7. Objections sales or users are likely to raise and honest responses.
8. Evidence gaps and exact research needed, such as win-loss interviews or pricing validation.
9. What not to claim because it is unsupported.

Avoid vendor-bashing and invented feature claims. Use confidence labels where evidence is thin.
```

## Example usage notes
Include real customer quotes or win-loss notes if possible. The strongest part of the output is often the honest evidence-gap list.

## Useful variations
- For open-source competition, include community, extensibility, and operational ownership.
- For enterprise sales, include procurement, security review, and implementation services.
- For a startup category, focus on workflow change rather than only product features.

## Quality checklist
- Alternatives include doing nothing.
- Claims are evidence-tied.
- The analysis is segment-specific.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
