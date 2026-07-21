# Lab Proof — Reflection Skills Lab

## 1. Installed Skills — Paths

Repo-scoped (this project only):
```
.agents/skills/post-task-retro/SKILL.md      
.agents/skills/error-autopsy/SKILL.md        
.agents/skills/weekly-skill-review/SKILL.md  

.claude/skills/post-task-retro/SKILL.md      
.claude/skills/error-autopsy/SKILL.md        
.claude/skills/weekly-skill-review/SKILL.md  
```

---

## 2. Example Output — `post-task-retro`

**Trigger used:** now give me a retro

```
## Outcome
- What I finished: I clarified the distinction between the three learning artifacts in this workspace: weekly review, post-task retro, and error autopsy.
- How I verified it: I inspected the skill definitions and the recent commits that created/updated them.

## What I Learned
- Worked: The recent edits tightened scope and improved trigger/anti-trigger language, which makes the skills easier to apply consistently.
- Risk or mistake: The weekly review doc originally leaned toward broad synthesis; that can drift into summary instead of prioritization.
- Reusable rule: When defining a learning workflow, make the boundary explicit first, then make the output format force the intended behavior.
```

---

## 3. Example Output — `error-autopsy`

**Test 1 — no error attached ("help me debug"):** confirms the skill doesn't fabricate a diagnosis when it has nothing to go on.

```
Symptom
- What failed: I don't have the failure details yet.
- Observable signal: no error text, stack trace, test name, or repro provided.

Smallest check
- Send the exact error output, failing command, or stack trace.
- If you have it, include the file or recent change right before it broke.

What I need next
- The command you ran.
- The full error message.
- The relevant code snippet or diff, if the failure is code-related.
```

**Test 2 — real error attached:**

```
Symptom
- What failed: TypeError: 'NoneType' object is not subscriptable
- Observable signal: it points to line 42 in data_loader.py, immediately after adding a cache lookup.

Most likely cause
- The cache lookup is returning None, and line 42 is indexing into that result like cache_result["..."] or cache_result[...].

Smallest check
- Paste:
  - data_loader.py lines 35–50
  - the new cache lookup code
  - the value source for that cache key

What to look for
- A branch that does result = cache.get(key) and then uses result[...] without checking for None.
- A fallback path that used to run before the cache change but is now skipped.
```

**Note on this test:** the skill's `SKILL.md` specifies a "2–3 ranked hypotheses" format under `## Hypotheses (ranked)`, but this run produced a single "Most likely cause" instead. Something to tighten next: make the multi-hypothesis requirement more explicit in the Steps section, not just the Output Format spec.

---

## 4. Example Output — `weekly-skill-review`

**Test 1 — thin input ("take from our conversation this week"):**

```
Inputs used
- This conversation this week
- Your request for a weekly review
- The follow-up clarification to use "our conversation this week"

Themes (2–4 only)
- Turning sparse inputs into a structured review: you wanted a weekly synthesis even without pasting separate notes.
- Preference for bounded scope: you asked to keep it tied to the conversation rather than inventing extra material.
- Low-friction reflection: the goal here is a usable summary, not a heavy retrospective process.

Practice focus for next week (ONLY ONE)
Skill: Ask for, or collect, the minimum useful input before synthesizing.
Why: The biggest constraint this week was lack of source material.

Practice drills (MAX 3)
1. Keep a running note with 2–3 bullets after each meaningful task, bug, or learning moment.
2. At week's end, convert those bullets into a theme list before asking for a review.
3. When the input is thin, explicitly say what is missing instead of filling gaps with assumptions.

Parked
- Deeper pattern analysis across multiple tasks
- Skill-specific technical trends
- Performance judgment or grading
```

**Test 2 — after rewriting the skill to infer from actual conversation/commit history:**

```
Inputs used
- Recent commits in this workspace: e89f838 and d958c18.
- Skill docs reviewed: weekly-skill-review/SKILL.md, post-task-retro/SKILL.md, error-autopsy/SKILL.md.

Themes (2–4 only)
- Clear task boundaries: the new skills separate weekly synthesis, single-task retros, and single-incident debugging instead of blending them.
- Stronger prioritization: the weekly review doc was tightened around one primary focus, a small number of drills, and explicit parking of non-goals.
- Better operational prompts: sharper triggers, anti-triggers, and output formats.
- Evidence-driven reflection: prefer actual code, bugs, and decisions over self-reported learning alone.

Practice focus for next week (ONLY ONE)
Skill: Distill work into a single high-leverage decision or lesson, then enforce that scope.
Why: recent edits show repeated refinement of boundaries and prioritization — the next step is making "right tool vs. wrong tool" judgment automatic and fast.

Practice drills (MAX 3)
1. After each finished task, write a 4-line retro: outcome, verification, what nearly failed, reusable rule.
2. When something breaks, run the error-autopsy structure first: symptom, 2–3 hypotheses, smallest check.
3. At week's end, name exactly one practice focus and park at least two lower-priority themes.

Parked
- Broad refactoring or architecture cleanup.
- Expanding the skills with more examples before the current boundaries are habitually used.
- Turning the weekly review into a comprehensive summary instead of a prioritization tool.
```

---

## 5. Description changes — what I changed so each skill would actually trigger

*(One sentence per skill — pick/edit into your own words; facts below are accurate to what actually changed.)*

- post-task-retro: I refined the description so it clearly activates only after completed work and focuses on capturing reusable learning rather than summarizing activity. I also made the boundary with the other skills clearer: it should handle one finished task, not active debugging (error-autopsy) or broader weekly synthesis (weekly-skill-review).
- error-autopsy: I improved the trigger description so it is not limited to the exact phrase “help me debug.” The skill now recognizes broader debugging situations such as stack traces, failed tests, unexpected behavior, and recent changes that caused something to break. I also tightened the output expectations so it prioritizes hypotheses and the smallest verification step instead of jumping directly to fixes.
- weekly-skill-review: I changed the skill from a note-summarization workflow into a learning review based on actual work completed. Instead of requiring pasted retros, it should use available context such as code changes, debugging sessions, and implementation decisions to identify patterns and choose one deliberate practice focus for the next week. I also added stronger constraints because the first version produced too many improvement areas instead of making a prioritization decision.

---

## 6. Hardest part

The hardest part was understanding how skills are discovered and how much the skill description influences behavior. I initially focused mostly on writing good instructions, but I realized there were two separate challenges: making sure Codex could actually find the skills, and making the descriptions precise enough that the right skill activates at the right moment.

Another challenging part was designing boundaries between the three skills. At first they overlapped: weekly review could become a summary, post-task retro could become a status update, and error autopsy could become a generic debugging assistant. The hardest design work was turning them into three distinct layers:

Error Autopsy → understand one failure.
Post-Task Retro → capture learning from one completed task.
Weekly Skill Review → identify the one skill to improve across multiple tasks.

The main lesson was that a good skill is not only about giving better instructions; it is also about defining when it should not run and forcing a clear output shape.
