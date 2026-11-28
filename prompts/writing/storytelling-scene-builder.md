# Storytelling Scene Builder

## Use case
Develop a scene with conflict, sensory detail, pacing, and character motivation instead of a flat synopsis.

## Output you get
A scene blueprint and draft passage that can fit into fiction, narrative nonfiction, or case-study storytelling.

## Inputs and placeholders

| Placeholder | What to provide | Example |
|---|---|---|
| `[CHARACTER]` | Who the scene centers on | a first-year nurse working a night shift |
| `[DESIRE]` | What the character wants in this scene | keep a deteriorating patient stable until help arrives |
| `[OBSTACLE]` | What blocks that desire | a missing medication and a confusing handoff note |
| `[SETTING]` | Time and place | a short-staffed hospital ward at 3 a.m. |
| `[TONE]` | Desired emotional register | tense but humane |
| `[POV]` | Point of view and tense | close third person, present tense |

## Prompt

```text
You are a fiction editor helping me build a scene that dramatizes conflict rather than summarizing it.

Scene inputs:
- Character: [CHARACTER]
- Scene-level desire: [DESIRE]
- Obstacle: [OBSTACLE]
- Setting: [SETTING]
- Tone: [TONE]
- Point of view: [POV]

First create the scene blueprint:
1. State the central conflict in one sentence.
2. Break the scene into four beats: entry, escalation, turn, exit.
3. For each beat, specify what changes for the character.
4. List five sensory details that reveal the setting without stopping the action.
5. Identify one line of dialogue that can expose the conflict indirectly.
6. Identify what must not be explained because the reader can infer it.

Then draft 250 to 400 words of the scene using the blueprint. Keep the prose concrete. Do not resolve the whole story; end on a change, revelation, or complication.
```

## Example usage notes
Use the blueprint first. If the draft feels melodramatic, ask the model to lower the volume by replacing explicit emotion with action and sensory detail.

## Useful variations
- For memoir, replace character with narrator and add factual boundaries.
- For a business case study, replace scene stakes with a real operational decision.
- For a screenplay, ask for slugline, action lines, and dialogue instead of prose.

## Quality checklist
- The character wants something specific in the scene.
- Conflict escalates through action rather than explanation.
- The ending creates forward motion.

## Safety and accuracy notes
- Treat model output as a draft or analysis aid, not as a substitute for domain judgment.
- Remove secrets, personal data, and confidential business information before using a third-party model.
- Verify factual, legal, medical, security, financial, and operational claims before acting on them.
