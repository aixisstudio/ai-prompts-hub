# Research Brief Synthesizer

## Use case
Synthesize multiple sources into a concise research brief that preserves disagreement and evidence quality.

## Output you get
A decision-oriented brief with claims, evidence strength, source conflicts, and open questions.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[QUESTION]` | The research question | Should we adopt event sourcing for billing? |
| `[SOURCES]` | Notes, excerpts, links summaries, or source text | paste source notes |
| `[DECISION]` | Decision or audience using the research | architecture team choosing next billing design |
| `[SCOPE]` | In-scope and out-of-scope areas | focus on operational complexity, not vendor pricing |
| `[TIME]` | Time period or freshness constraints | prioritize evidence from the last five years |

## Prompt

```text
You are a research analyst preparing an evidence-aware brief.

Research question: [QUESTION]
Decision or audience: [DECISION]
Scope: [SCOPE]
Freshness constraints: [TIME]

Source material:
<sources>
[SOURCES]
</sources>

Produce a research brief:
1. Executive answer: best supported answer in three sentences, with confidence.
2. Evidence table: claim, supporting sources, contradicting sources, evidence quality, and caveats.
3. Points of consensus and points of genuine disagreement.
4. What is unknown or poorly evidenced.
5. Bias or limitations in the sources.
6. Decision implications: what the evidence means for this specific audience.
7. Recommended follow-up research, ranked by expected decision value.

Rules:
- Do not average away disagreement.
- Distinguish empirical evidence, expert opinion, and vendor marketing.
- If a source is missing methods or dates, treat it as weaker evidence.
- Do not invent citations or facts.
```

## Example usage notes
Use excerpts rather than bare links when possible. If using links, ask the model to state whether it actually has the content or only the citation metadata.

## Useful variations
- For market research, add competitor positioning and customer segments.
- For technical research, add reproducibility, benchmark conditions, and operational maturity.
- For policy research, add jurisdiction and date sensitivity.

## Quality checklist
- Evidence quality is differentiated.
- Disagreement is preserved.
- The brief connects research to a decision.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
