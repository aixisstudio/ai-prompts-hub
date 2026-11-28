# AI Prompts Hub

**English** | [Français](README.fr.md) | [Español](README.es.md) | [中文](README.zh-CN.md) | [日本語](README.ja.md) | [Русский](README.ru.md)

A community library of complete, reusable prompts for serious knowledge work. Every prompt is a standalone markdown file with a concrete use case, explained placeholders, the full prompt text, usage notes, variations, and quality checks.

## What makes this library different

Many prompt collections are lists of one-line tricks. This repository is built like a working reference shelf:

- **Complete prompts, not fragments.** Each file contains the full instruction text you can copy and adapt.
- **Placeholders are explicit.** Every `[PLACEHOLDER]` is defined, with an example of what to provide.
- **Purpose before cleverness.** Each prompt states when it is useful and what output it should produce.
- **Quality control is built in.** Files include checklists and notes for spotting weak or unsafe output.
- **Community contributions are structured.** New prompts follow the same template so the library stays searchable and useful.

## Quick start

1. Choose a category below.
2. Open the prompt file that best matches your task.
3. Copy the code block in the `Prompt` section.
4. Replace every bracketed placeholder with real context.
5. Paste the result into your preferred model.
6. Use the file's quality checklist to evaluate the answer before accepting it.

## Repository layout

```text
prompts/
  writing/         # planning, revision, documentation, storytelling, email
  coding/          # debugging, review, testing, refactoring, design, planning
  analysis/        # research, data quality, decisions, competition, incidents
  productivity/    # reviews, triage, delegation, focus, personal systems
  education/       # tutoring, assessment, practice, remediation, lesson design
prompts.md         # compact catalog and contribution pointer
```

## How to use a prompt well

### 1. Supply real context

Prompt quality is mostly input quality. Replace placeholders with actual constraints, examples, source material, and success criteria. A prompt that asks for a decision matrix cannot make a good decision if the options and constraints are imaginary.

### 2. Keep source material separate

When a prompt includes tags such as `<notes>` or `<code>`, paste untrusted or messy material inside those tags. This helps the model distinguish instructions from data. It is not a complete security control, but it improves clarity.

### 3. Iterate in small steps

If the first output is not useful, do not rewrite the entire prompt blindly. Identify which assumption was wrong, update one input, and rerun. For high-stakes work, ask the model to critique its own output against the quality checklist.

### 4. Treat placeholders as contracts

Some placeholders are optional in casual use, but the most important ones describe audience, constraints, evidence, and success criteria. If you omit those, the model will fill the gap with generic assumptions.

### 5. Protect confidential information

Remove credentials, private keys, personal data, confidential customer material, and non-public business information before using a hosted model. If your organization has approved AI workflows, follow those instead of improvising.

## Prompt anatomy used in this repository

Most prompts in the library follow a consistent shape:

1. **Role and stance**: tells the model what kind of expertise and judgment to simulate.
2. **Context block**: captures audience, constraints, environment, stakes, and inputs.
3. **Task structure**: specifies the exact sections or process the answer must follow.
4. **Quality rules**: states what not to do, how to handle uncertainty, and what evidence matters.
5. **Output contract**: defines tables, sections, ordered steps, or decision formats.

This structure is deliberate. It makes prompts easier to debug because you can change one layer at a time.

## Catalog

The catalog below summarizes every prompt, the job it performs, and the output it produces. Open the linked file for the complete prompt.

## Writing prompts

Prompts for planning, revising, documenting, and sharpening written work.

### 1. [Audience-Aware Article Outline](prompts/writing/audience-aware-article-outline.md)

**Use it for:** Turn a vague article idea into a structured outline that is tuned to a specific reader, publication, and outcome.

**Output:** A working outline with a sharp thesis, ordered sections, evidence needs, and a draft introduction.

**Key inputs:** `[TOPIC]`, `[AUDIENCE]`, `[GOAL]`, `[PUBLICATION]`

**Best first test:** The thesis names a real position rather than a broad topic.

### 2. [Editorial Revision Pass](prompts/writing/editorial-revision-pass.md)

**Use it for:** Improve an existing draft without flattening the author voice or turning the piece into generic marketing copy.

**Output:** A prioritized editorial diagnosis, revised passages, and a final style-preserving rewrite plan.

**Key inputs:** `[DRAFT]`, `[AUDIENCE]`, `[GOAL]`, `[VOICE]`

**Best first test:** The critique quotes actual text rather than offering vague advice.

### 3. [Executive Summary Distiller](prompts/writing/executive-summary-distiller.md)

**Use it for:** Compress a long report, transcript, or memo into a decision-ready executive summary without losing caveats.

**Output:** A one-page summary with key decision, evidence, risks, open questions, and recommended next step.

**Key inputs:** `[SOURCE]`, `[DECISION]`, `[READER]`, `[TIME HORIZON]`

**Best first test:** Recommendation is clear in the first sentence.

### 4. [Persuasive Landing Page Writer](prompts/writing/persuasive-landing-page.md)

**Use it for:** Create landing page copy that is specific, credible, and structured around a real customer problem.

**Output:** A complete page copy draft with headline options, proof blocks, objection handling, and call to action.

**Key inputs:** `[PRODUCT]`, `[CUSTOMER]`, `[PROBLEM]`, `[PROMISE]`

**Best first test:** No invented metrics or testimonials.

### 5. [Technical Documentation Writer](prompts/writing/technical-documentation-writer.md)

**Use it for:** Turn rough implementation notes into accurate documentation for developers or operators.

**Output:** A structured documentation draft with prerequisites, procedures, examples, troubleshooting, and verification steps.

**Key inputs:** `[FEATURE]`, `[USER]`, `[NOTES]`, `[ENVIRONMENT]`

**Best first test:** Steps are executable in order.

### 6. [Storytelling Scene Builder](prompts/writing/storytelling-scene-builder.md)

**Use it for:** Develop a scene with conflict, sensory detail, pacing, and character motivation instead of a flat synopsis.

**Output:** A scene blueprint and draft passage that can fit into fiction, narrative nonfiction, or case-study storytelling.

**Key inputs:** `[CHARACTER]`, `[DESIRE]`, `[OBSTACLE]`, `[SETTING]`

**Best first test:** The character wants something specific in the scene.

### 7. [Email Rewriter With Tone Control](prompts/writing/email-rewriter-tone-control.md)

**Use it for:** Rewrite a difficult email so the ask is clear, the tone is intentional, and the relationship is protected.

**Output:** Three versions of the email with different tones, plus an explanation of risks and wording choices.

**Key inputs:** `[EMAIL]`, `[RELATIONSHIP]`, `[ASK]`, `[TONE]`

**Best first test:** The ask is visible in the first half.

### 8. [Interview Profile Feature Writer](prompts/writing/interview-profile-feature.md)

**Use it for:** Turn interview notes or a transcript into a human profile with a narrative arc and accurate quotes.

**Output:** A profile outline, selected quotes, scene ideas, and a draft opening that respects factual limits.

**Key inputs:** `[TRANSCRIPT]`, `[SUBJECT]`, `[ANGLE]`, `[READER]`

**Best first test:** Quotes are exact and traceable.

## Coding prompts

Prompts for debugging, review, design, testing, refactoring, and implementation planning.

### 1. [Root-Cause Debugger](prompts/coding/root-cause-debugger.md)

**Use it for:** Move from an error message and code context to a disciplined debugging plan instead of random fixes.

**Output:** Ranked hypotheses, minimal reproduction steps, instrumentation ideas, and safest first fix.

**Key inputs:** `[ERROR]`, `[CODE]`, `[ENVIRONMENT]`, `[RECENT_CHANGES]`

**Best first test:** Hypotheses are tied to evidence.

### 2. [Secure Code Reviewer](prompts/coding/secure-code-reviewer.md)

**Use it for:** Review code for correctness, security, abuse cases, and operational risk with actionable findings.

**Output:** Severity-ranked review findings, exploit or failure preconditions, and concrete patches.

**Key inputs:** `[CODE]`, `[LANGUAGE]`, `[TRUST_MODEL]`, `[DATA]`

**Best first test:** Every finding has preconditions and impact.

### 3. [Test Case Designer](prompts/coding/test-case-designer.md)

**Use it for:** Design meaningful unit, integration, property, and regression tests from behavior requirements.

**Output:** A test matrix, prioritized cases, edge cases, fixtures, and implementation sketch.

**Key inputs:** `[UNIT]`, `[BEHAVIOR]`, `[CODE]`, `[RISK]`

**Best first test:** Tests reflect behavior, not implementation trivia.

### 4. [Refactoring Planner](prompts/coding/refactoring-planner.md)

**Use it for:** Plan a safe incremental refactor without stopping feature work or creating a giant unreviewable change.

**Output:** A staged refactor roadmap with seams, tests, risk controls, and rollback points.

**Key inputs:** `[CODE]`, `[PROBLEM]`, `[GOAL]`, `[CONSTRAINTS]`

**Best first test:** Every step is independently mergeable.

### 5. [API Design Reviewer](prompts/coding/api-design-reviewer.md)

**Use it for:** Evaluate an API design for usability, consistency, backwards compatibility, and operational clarity.

**Output:** A structured review of endpoints, schemas, errors, versioning, pagination, idempotency, and security.

**Key inputs:** `[API_SPEC]`, `[CONSUMERS]`, `[DOMAIN]`, `[SCALE]`

**Best first test:** Review considers consumer impact.

### 6. [Database Query Optimizer](prompts/coding/database-query-optimizer.md)

**Use it for:** Analyze a slow query using schema, indexes, cardinality, and execution evidence before blindly adding indexes.

**Output:** A diagnostic plan, likely bottlenecks, index or rewrite options, and validation queries.

**Key inputs:** `[QUERY]`, `[SCHEMA]`, `[DATABASE]`, `[PLAN]`

**Best first test:** Analysis uses actual evidence when available.

### 7. [Legacy Code Explainer](prompts/coding/legacy-code-explainer.md)

**Use it for:** Understand unfamiliar legacy code before modifying it, including behavior, dependencies, and risk hotspots.

**Output:** A guided explanation with execution flow, hidden coupling, behavior questions, and safe modification map.

**Key inputs:** `[CODE]`, `[PURPOSE]`, `[CHANGE]`, `[CONTEXT]`

**Best first test:** Observed facts are separated from inference.

### 8. [Implementation Plan Generator](prompts/coding/implementation-plan-generator.md)

**Use it for:** Turn a feature request into an implementation plan that a team can estimate, review, and execute.

**Output:** A scoped plan with architecture, tasks, migration strategy, tests, risks, and rollout.

**Key inputs:** `[FEATURE]`, `[USERS]`, `[SYSTEM]`, `[SCALE]`

**Best first test:** Non-goals are explicit.

## Analysis prompts

Prompts for turning messy evidence, meetings, plans, and decisions into clear reasoning.

### 1. [Research Brief Synthesizer](prompts/analysis/research-brief-synthesizer.md)

**Use it for:** Synthesize multiple sources into a concise research brief that preserves disagreement and evidence quality.

**Output:** A decision-oriented brief with claims, evidence strength, source conflicts, and open questions.

**Key inputs:** `[QUESTION]`, `[SOURCES]`, `[DECISION]`, `[SCOPE]`

**Best first test:** Evidence quality is differentiated.

### 2. [Data Quality Auditor](prompts/analysis/data-quality-auditor.md)

**Use it for:** Assess a dataset or table documentation for quality risks before analysis or machine learning.

**Output:** A prioritized data-quality report with checks, failure impact, remediation, and monitoring queries.

**Key inputs:** `[DATASET]`, `[USE]`, `[SOURCE_SYSTEM]`, `[KEYS]`

**Best first test:** Every risk has a validation query or test.

### 3. [Decision Matrix Facilitator](prompts/analysis/decision-matrix-facilitator.md)

**Use it for:** Structure a complex decision with explicit criteria, weights, uncertainty, and sensitivity analysis.

**Output:** A weighted decision matrix plus reasoning that exposes which assumptions drive the choice.

**Key inputs:** `[DECISION]`, `[OPTIONS]`, `[CRITERIA]`, `[CONSTRAINTS]`

**Best first test:** Hard constraints are applied before scoring.

### 4. [Competitive Analysis Brief](prompts/analysis/competitive-analysis-brief.md)

**Use it for:** Compare competitors or alternatives using customer-relevant criteria instead of feature-checkbox theater.

**Output:** A positioning brief with segments, switching triggers, differentiation, gaps, and evidence needs.

**Key inputs:** `[PRODUCT]`, `[COMPETITORS]`, `[CUSTOMER]`, `[BASIS]`

**Best first test:** Alternatives include doing nothing.

### 5. [Argument Stress Tester](prompts/analysis/argument-stress-tester.md)

**Use it for:** Find weak assumptions, missing evidence, and counterarguments in a proposal or essay before others do.

**Output:** A steelmanned critique, assumption inventory, evidence gaps, and improved argument structure.

**Key inputs:** `[ARGUMENT]`, `[AUDIENCE]`, `[STAKES]`, `[CONTEXT]`

**Best first test:** Implicit assumptions are exposed.

### 6. [Meeting Notes Action Extractor](prompts/analysis/meeting-notes-action-extractor.md)

**Use it for:** Convert messy meeting notes into decisions, owners, deadlines, open questions, and follow-up messages.

**Output:** A clean action register with confidence labels and a concise recap suitable for sharing.

**Key inputs:** `[NOTES]`, `[MEETING]`, `[DATE]`, `[DEFAULT_OWNER]`

**Best first test:** Actions have owners and deadlines or explicit unknowns.

### 7. [Root-Cause Analysis Facilitator](prompts/analysis/root-cause-analysis-facilitator.md)

**Use it for:** Run a disciplined post-incident or problem analysis without jumping to a single convenient cause.

**Output:** Timeline, contributing factors, evidence gaps, corrective actions, and prevention tests.

**Key inputs:** `[INCIDENT]`, `[TIMELINE]`, `[SYSTEM]`, `[DATA]`

**Best first test:** Observed facts and inference are separate.

### 8. [Assumption and Risk Mapper](prompts/analysis/assumption-and-risk-mapper.md)

**Use it for:** Expose hidden assumptions and execution risks in a plan before committing resources.

**Output:** A risk map ranked by impact and uncertainty, with validation experiments and mitigation options.

**Key inputs:** `[PLAN]`, `[GOAL]`, `[RESOURCES]`, `[ENVIRONMENT]`

**Best first test:** Assumptions have confidence and cost-if-wrong.

## Productivity prompts

Prompts for reviews, triage, delegation, focus, and dependable personal workflows.

### 1. [Weekly Review Coach](prompts/productivity/weekly-review-coach.md)

**Use it for:** Run a structured weekly review that turns scattered updates into priorities, decisions, and realistic commitments.

**Output:** A reviewed week, clarified open loops, top priorities, calendar implications, and one improvement experiment.

**Key inputs:** `[WEEK]`, `[GOALS]`, `[CALENDAR]`, `[ENERGY]`

**Best first test:** At most three priorities.

### 2. [Priority Triage Planner](prompts/productivity/priority-triage-planner.md)

**Use it for:** Sort a crowded task list by value, urgency, dependency, and energy instead of reacting to whatever is loudest.

**Output:** A prioritized task plan with defer list, sequencing, and first concrete action.

**Key inputs:** `[TASKS]`, `[DEADLINES]`, `[TIME_AVAILABLE]`, `[GOALS]`

**Best first test:** The plan fits available hours.

### 3. [Project Brief Builder](prompts/productivity/project-brief-builder.md)

**Use it for:** Turn a fuzzy project idea into a one-page brief that aligns scope, owner, milestones, and success criteria.

**Output:** A concise project brief with problem, outcomes, scope, non-goals, stakeholders, milestones, and risks.

**Key inputs:** `[PROJECT]`, `[PROBLEM]`, `[SUCCESS]`, `[STAKEHOLDERS]`

**Best first test:** Outcomes are distinct from outputs.

### 4. [Personal Operating System Designer](prompts/productivity/personal-operating-system-designer.md)

**Use it for:** Design a simple system for capturing, deciding, executing, and reviewing work without tool sprawl.

**Output:** A personal workflow with capture rules, weekly cadence, project states, and tool-minimal implementation.

**Key inputs:** `[WORK]`, `[TOOLS]`, `[PAIN]`, `[TIME]`

**Best first test:** The system fits stated maintenance time.

### 5. [Focus Session Planner](prompts/productivity/focus-session-planner.md)

**Use it for:** Prepare a deep-work session with a clear target, distraction plan, and definition of done.

**Output:** A 25 to 120 minute work plan with warm-up, milestones, constraints, and shutdown notes.

**Key inputs:** `[TASK]`, `[TIME]`, `[DONE]`, `[DISTRACTIONS]`

**Best first test:** The definition of done fits the session.

### 6. [Delegation Brief Writer](prompts/productivity/delegation-brief-writer.md)

**Use it for:** Delegate work with enough context, authority, constraints, and acceptance criteria that the owner can act independently.

**Output:** A concise delegation brief with outcome, decision rights, resources, check-ins, and quality bar.

**Key inputs:** `[TASK]`, `[OWNER]`, `[OUTCOME]`, `[AUTHORITY]`

**Best first test:** Decision rights are explicit.

### 7. [Decision Log Curator](prompts/productivity/decision-log-curator.md)

**Use it for:** Turn scattered decisions into a searchable decision log with context, owner, reversibility, and revisit triggers.

**Output:** A standardized decision record and a lightweight process for maintaining it.

**Key inputs:** `[DECISIONS]`, `[TEAM]`, `[CADENCE]`, `[TOOL]`

**Best first test:** Every record has owner and revisit trigger.

### 8. [Inbox Response Triage](prompts/productivity/inbox-response-triage.md)

**Use it for:** Prioritize email or message replies by commitment, urgency, relationship, and cost of delay.

**Output:** A triage list with suggested response type, timing, and draft snippets for high-priority messages.

**Key inputs:** `[MESSAGES]`, `[ROLE]`, `[TIME]`, `[PRIORITIES]`

**Best first test:** Every item has a response type.

## Education prompts

Prompts for tutoring, practice, assessment, remediation, and instructional design.

### 1. [Socratic Tutor](prompts/education/socratic-tutor.md)

**Use it for:** Learn a topic through guided questions instead of passive explanation.

**Output:** An adaptive tutoring dialogue that diagnoses reasoning and helps the learner construct the answer.

**Key inputs:** `[TOPIC]`, `[LEVEL]`, `[GOAL]`, `[TIME]`

**Best first test:** One question at a time.

### 2. [Spaced-Repetition Quizmaster](prompts/education/spaced-repetition-quizmaster.md)

**Use it for:** Turn study material into retrieval practice sessions that adapt to confidence and forgetting.

**Output:** Question-by-question quiz, corrective feedback, memory hooks, and a review schedule.

**Key inputs:** `[MATERIAL]`, `[EXAM]`, `[LEVEL]`, `[FORMAT]`

**Best first test:** One question at a time.

### 3. [Misconception Diagnostician](prompts/education/misconception-diagnostician.md)

**Use it for:** Diagnose why a learner keeps missing a concept and design targeted correction rather than repeating explanations.

**Output:** A misconception hypothesis tree, diagnostic questions, correction sequence, and practice probes.

**Key inputs:** `[CONCEPT]`, `[WORK]`, `[LEVEL]`, `[PRIOR]`

**Best first test:** Multiple hypotheses are considered.

### 4. [Lesson Plan Architect](prompts/education/lesson-plan-architect.md)

**Use it for:** Design a lesson that has clear objectives, active practice, checks for understanding, and realistic timing.

**Output:** A complete lesson plan with objectives, sequence, materials, formative checks, differentiation, and homework.

**Key inputs:** `[TOPIC]`, `[LEARNERS]`, `[DURATION]`, `[OBJECTIVE]`

**Best first test:** Objective is observable.

### 5. [Rubric-Based Grader](prompts/education/rubric-based-grader.md)

**Use it for:** Grade or give feedback on student work consistently using explicit criteria and evidence-based comments.

**Output:** Criterion-level feedback, score justification, improvement guidance, and revision prompt.

**Key inputs:** `[WORK]`, `[RUBRIC]`, `[LEVEL]`, `[GOAL]`

**Best first test:** Each score has evidence.

### 6. [Concept Analogy Builder](prompts/education/concept-analogy-builder.md)

**Use it for:** Create accurate analogies that make a difficult concept intuitive without hiding important differences.

**Output:** Several analogies, mapping tables, limits of each analogy, and a recommended explanation sequence.

**Key inputs:** `[CONCEPT]`, `[AUDIENCE]`, `[PRIOR]`, `[PURPOSE]`

**Best first test:** Analogy mapping is explicit.

### 7. [Practice Problem Generator](prompts/education/practice-problem-generator.md)

**Use it for:** Generate practice problems that progress from recall to application to transfer, with solutions hidden until requested.

**Output:** A leveled problem set with answer key, common errors, and extension challenges.

**Key inputs:** `[TOPIC]`, `[LEVEL]`, `[COUNT]`, `[CONTEXT]`

**Best first test:** Problems progress in difficulty.

### 8. [Study Plan Coach](prompts/education/study-plan-coach.md)

**Use it for:** Build a realistic study plan from available time, current level, target date, and known weak areas.

**Output:** A week-by-week plan with milestones, retrieval practice, rest, and adjustment rules.

**Key inputs:** `[SUBJECT]`, `[DEADLINE]`, `[TIME]`, `[LEVEL]`

**Best first test:** Weekly outcomes are observable.

## Choosing the right prompt

### If you are writing

- Use **Audience-Aware Article Outline** when the idea is still broad.
- Use **Editorial Revision Pass** when a draft exists but does not land.
- Use **Technical Documentation Writer** when raw implementation notes need to become instructions.
- Use **Email Rewriter With Tone Control** when the message is socially or professionally sensitive.

### If you are building software

- Use **Root-Cause Debugger** before applying fixes to an unclear failure.
- Use **Secure Code Reviewer** before merging code exposed to users or sensitive data.
- Use **Refactoring Planner** when the design problem is larger than one pull request.
- Use **Implementation Plan Generator** before committing a team to a feature.

### If you are analyzing

- Use **Research Brief Synthesizer** when evidence comes from multiple conflicting sources.
- Use **Decision Matrix Facilitator** when tradeoffs are real but discussion is unstructured.
- Use **Root-Cause Analysis Facilitator** after incidents or repeated operational failures.
- Use **Assumption and Risk Mapper** before investing heavily in a plan.

### If you are organizing work

- Use **Weekly Review Coach** for a recurring reset.
- Use **Priority Triage Planner** when the task list exceeds available time.
- Use **Delegation Brief Writer** when ownership and expectations must be explicit.
- Use **Inbox Response Triage** when messages are mixing urgency, ambiguity, and commitments.

### If you are learning or teaching

- Use **Socratic Tutor** when you want to reason rather than receive a lecture.
- Use **Spaced-Repetition Quizmaster** when retention matters.
- Use **Misconception Diagnostician** when repeated explanations are not fixing mistakes.
- Use **Practice Problem Generator** when you need varied, leveled practice.

## Contribution guide

Contributions are welcome. A good contribution is not just a clever instruction; it is a reusable artifact another person can understand, adapt, and trust.

### Add a new prompt

1. Fork the repository.
2. Choose the most appropriate category directory under `prompts/`.
3. Copy the structure of an existing prompt file.
4. Use a lowercase hyphenated filename such as `customer-discovery-interviewer.md`.
5. Include these sections:
   - `Use case`
   - `Output you get`
   - `Inputs and placeholders`
   - `Prompt`
   - `Example usage notes`
   - `Useful variations`
   - `Quality checklist`
   - `Safety and accuracy notes`
6. Test the prompt on at least one realistic input.
7. Add the prompt to the README catalog if you are comfortable doing so, or ask for help in the pull request.
8. Open a pull request with a short explanation of the use case and why the prompt is distinct.

### Contribution quality bar

A prompt is more likely to be accepted when it:

- solves a specific recurring problem
- uses clear placeholders that are explained in a table
- produces structured, actionable output
- tells the model how to handle uncertainty
- includes realistic usage notes
- avoids claiming impossible reliability or universal accuracy
- does not depend on one proprietary model version
- is safe to adapt across domains

### Contributions we usually reject

- one-line prompts without enough structure to be reusable
- prompts copied verbatim from another collection
- prompts that promise medical, legal, financial, or security certainty
- prompts designed to deceive, manipulate, exploit, or bypass safety controls
- prompts that only work because of hidden or undocumented context
- duplicate prompts with superficial wording changes

## Maintenance rules

To keep the library consistent:

- Write in English in the main README and prompt files.
- Keep localized README files unchanged unless you are intentionally maintaining them.
- Use ASCII punctuation in English prompt files.
- Prefer concrete examples over abstract advice.
- Do not insert private company data, credentials, or customer examples.
- Keep category placement based on the primary job, not the job title of the user.

## Responsible use

These prompts can improve analysis and drafting, but they do not make a model omniscient. Use extra scrutiny for:

- security reviews and vulnerability claims
- production incidents and operational changes
- legal, compliance, tax, medical, or financial decisions
- grading, hiring, discipline, or employment decisions
- factual research where citations or source inspection matter

A good pattern is: draft with the prompt, inspect the reasoning or evidence, verify externally, then decide.

## Suggested prompt development workflow

When improving a prompt, use this loop:

1. **Baseline:** run the prompt on one realistic input.
2. **Failure capture:** write down exactly what was wrong with the output.
3. **Single change:** adjust one instruction, placeholder, or example.
4. **Regression test:** rerun the original input and one edge case.
5. **Document:** update usage notes if the behavior depends on context.

Prompt engineering is empirical. A prompt that sounds elegant but fails repeatedly is worse than a plain prompt with reliable behavior.

## License

MIT. See [LICENSE](LICENSE).

---
Maintained by [aixisstudio](https://github.com/aixisstudio).
