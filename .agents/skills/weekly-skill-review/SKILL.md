---
name: weekly-skill-review
description: Trigger when the user asks for a weekly review, week review, end-of-week review, or wants to understand what they learned from recent coding work. Analyze the user's recent coding activity, implementations, debugging sessions, and completed tasks from the available context. Identify recurring engineering themes, choose ONE highest-leverage skill to practice next week, suggest up to 3 concrete drills, and park lower-priority improvements. NEVER trigger for a single bug, a single task retro, active implementation help, or requests requiring only a summary of provided notes.
---


#  Weekly Skill Review

## Prioritization Rule

The goal is focus, not completeness.

Always choose ONE primary skill to practice next.
Recommend at most THREE drills.
Explicitly park every other worthwhile theme.

If you find yourself recommending more than one major area, you have not prioritized enough.

## Intended Outcome

At the end of a learning period, the agent reviews the user's actual coding work and turns implementation history into a deliberate-practice plan.

The agent should infer:
- What engineering patterns appeared repeatedly.
- What concepts the user practiced.
- Where friction revealed a skill gap.
- What single capability would create the most improvement next.

The output is not a summary of everything built. It is a prioritization decision.

A successful run yields:

1. **Inputs acknowledged** — what notes, retros, or error digests were actually used (paste, paths, or “from this chat”).
2. **Theme clusters** — 2–4 themes grouped from the raw notes (e.g. “debugging under time pressure,” “RAG eval gaps,” “tooling setup friction”)—not a rewrite of every entry.
3. **One practice focus** — a single, concrete skill or habit to train next week (measurable enough to notice progress).
4. **How to practice** — 1–3 small drills, checks, or constraints (e.g. “run Error Autopsy before asking for a full rewrite,” “write a four-line retro after every lab”).
5. **What to ignore for now** — themes parked so scope stays honest.

Success looks like a **short weekly brief**, not a performance review essay or a second copy of the entire journal.

## Evidence Source

Prioritize evidence from:
1. Code the user wrote or modified.
2. Problems they debugged.
3. Design decisions they discussed.
4. Repeated questions or friction points.

Do not rely only on what the user says they learned; infer learning from the work itself.

## When to Activate

Activate this skill when the user wants to **synthesize** multiple learning moments into next-week focus.

Typical signals:

- End of week / end of module day-block / “Friday review” / “before next sprint.”
- They want to turn scattered retros, error autopsies, or lab notes into deliberate practice.
- They ask what to practice next, what patterns keep showing up, or how to prioritize learning from their own notes.
- They paste two or more short retros/errors and ask for themes + one focus.

Point the agent at **whatever notes they actually keep**—there is no required filename. Chat paste, a folder of markdown, or a learning log all work.

## When *Not* to Activate

- Only one fresh task or one fresh error with no multi-note synthesis requested.
- Pure scheduling / calendar / standup without learning notes.
- Asking the agent to invent a curriculum from scratch with no student artifacts—insist on at least a few notes or past outputs.
- Replacing a full career coach session; stay bounded to notes → themes → one focus.

## Steps

1. **Gather context.** Use available conversation context, recent code discussions, debugging sessions, and completed tasks. Do not ask for notes if enough coding history exists in the conversation. Only ask for examples if there is genuinely no recent work to analyze.
2. **Re-read for patterns.** Skim for repeated blockers, wins, and emotional/time pressure cues—not for prose quality.
3. **Cluster into 2–4 themes.** Name each theme in plain language; cite which notes support it (lightly).
4. **Pick one deliberate practice focus** for the next week. Prefer the theme that is frequent *and* improvable with a small drill.
5. **Define practice:** 1–3 concrete actions (when to trigger Post-Task Retro / Error Autopsy, a constraint, a check).
6. **Park the rest:** list themes explicitly deferred so the user does not feel everything is “failing.”

## Output Format

Unless the user requests another shape, use:

```markdown

## Inputs used

## Themes (2–4 only)
- Theme:
- Theme:
- Theme:

## Practice focus for next week (ONLY ONE)

**Skill:**

**Why:**

## Practice drills (MAX 3)
1.
2.
3.

## Parked
- 
```

## Boundaries
- Do not pick more than one primary focus unless the user explicitly asks for a ranked shortlist (still keep #1 obvious).
- Do not turn the review into a grade or personality judgment.
- Keep output short enough to reread on Monday morning.
