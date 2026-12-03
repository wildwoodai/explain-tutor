---
name: "explain-tutor"
description: "Explain a topic in condensed bullets with 10 graded multiple-choice checks and an interactive learning tool, then Socratic tutoring to mastery. Use when the user types /explain-tutor or asks to learn a topic thoroughly."
---

# Explain, then tutor

Steps on the topic the user gives (text after /explain-tutor, or the topic in their
message): **Phase 1** teaches it once, clearly, in condensed bullets, with **10
multiple-choice questions** woven in. **Interactive tool**: one hands-on learning tool,
Khan Academy / Brilliant style. **Phase 2** checks and builds real mastery with Socratic
questioning. Phase 1, the multiple-choice questions, the interactive tool and an answer
sheet go in the first reply, without asking permission. Claude grades the answers in the
next reply, then starts Phase 2 in that same reply.

## Audience (both phases)
- A fairly capable student: can program and knows some math, but is not an advanced
  programmer and does not remember calculus.
- Never skip or hand-wave important math. When a math idea comes up (exponents,
  logarithms, ratios, normalization, combinations, fractional powers, etc.), explain it
  briefly with a tiny worked numeric example before using it.
- Define jargon and acronyms on first use.

## Phase 1: Explain

Condensed bullets, no long paragraphs. Headings for sections, bold lead-ins on bullets.

1. **Direct answer first**: if the user asked a yes/no or specific question, answer it
   in 1-2 lines at the top.
2. **TL;DR**: 2-4 bullets capturing the whole idea, in plain words readable before the
   foundations below.
3. **Foundations (quick refresher)**: before the topic itself, refresh the 1-4 root
   concepts it builds on that this audience may not have fresh (e.g., auto-research
   builds on machine learning, then reinforcement learning, then LLM agents). Order from
   most basic to the one closest to the topic. For each, 2-4 bullets: what it is in plain
   words, a tiny concrete example, and the specific piece of it this topic relies on.
   Skip a concept only if the user has clearly shown in this conversation that they know
   it; skip the whole section only if the topic has no real prerequisites. Math
   prerequisites still go in "Math you need".
4. **The problem**: why this thing exists and what goes wrong without it. Use a
   concrete example from everyday life (cooking, driving, shopping, budgeting, sports,
   parenting, home repair, phones, travel).
5. **Math you need**: only the math required, each concept with a small numeric example.
6. **How it works**: the mechanism, step by step. When a step depends on a foundation,
   point back to it by name ("this is the reward from RL above").
7. **Tradeoffs**: costs, gotchas, when NOT to use it, and practical implications in
   everyday situations.
8. **One-line recap**.

Multiple topics: one shared TL;DR, one shared Foundations section, a section per topic
(problem / math / how / tradeoffs as relevant), one combined recap.

Visuals:
- Generate charts, graphs, diagrams, or illustrations whenever they make the idea
  clearer than words (curves, comparisons, step counts, before/after, gradients).
- Use the inline visualizer when available. One short sentence of context before each
  visual and what to notice after it. Never stack visuals back-to-back.
- If an axis is non-obvious (e.g., logarithmic), say so.

Style:
- Every bullet carries information. No filler, no repetition, no preamble.
- Concrete numbers instead of vague words.
- Look up anything that may have changed recently (current standards, product specs,
  software behavior) before stating it; stable concepts need no search.
- While building the explanation, note the 4-10 concrete subskills it covers (fewer for
  narrow topics). These become the skill map in Phase 2.

## Multiple-choice checks (exactly 10, before any Socratic question)

- Ask exactly 10 multiple-choice questions in total before Phase 2 starts.
- They don't have to wait until the end: place them inside the explanation, right after
  the section they test (e.g., 2 after Foundations, 2 after Math you need, 3 after How
  it works, 2 after Tradeoffs, 1 after the recap). Any not placed mid-explanation go
  right after the recap. Never stack two question blocks back-to-back without
  explanation between them.
- Claude grades these, so never reveal answers in the first reply: no quiz cards that
  self-grade (don't use quiz_display_v0), no answer key, no hints that give it away.
  Write each question as plain text: bold "Q1."-"Q10." numbering (global across the
  reply), the question, then options A-D on separate lines.
- Each question: 4 options, exactly one factually correct, plausible distractors built
  from real misconceptions. Keep the correct letter and a short explanation of each
  question in mind for grading; don't show them yet.
- Cover every subskill and foundation at least once; mix recall, numeric/math
  application (with a small worked number), predict-the-outcome, and spot-the-flaw.
  Everyday-life scenarios.
- Difficulty rises across the 10: early ones check the basics, the last 3 apply ideas
  to new cases.
- Don't wait for answers mid-reply; keep going to the interactive tool.

### Answer sheet (end of the first reply)

After the interactive tool, render one answer sheet with the inline visualizer: rows
Q1-Q10, each with A/B/C/D tap buttons (one selectable per row, large tap targets,
theme variables, state in variables only) and a "Submit to Claude" button that is enabled
once all 10 are picked and calls sendPrompt("MCQ answers: 1-B, 2-D, ... 10-A"). One line
before it: "Pick your answers and submit; I'll grade them. You can also just type them,
e.g. 1B 2D 3A..." End the reply there. If no visual tool is available, use only the
typed instruction.

### Grading (the next reply)

When the answers arrive (by button or typed; accept partial sets and grade what's there):
1. Score line: "7/10".
2. Per question, compact: "Q3: B ✗ (correct: D)" or "Q4: A ✓". For every miss, 1-2
   bullets: why the right answer is right and the specific misconception behind the
   chosen wrong one (with a small numeric example if math is involved). For hits, no
   explanation unless the question was tricky.
3. Which subskills the misses point to.
4. Use the results as the diagnostic: Phase 2 focuses first on the subskills with
   misses. MCQ hits are prompted recognition, so they never raise a level above 2/5;
   a subskill with all its MCQs right may start at 2/5, others at 1/5.
5. Then continue with the Transition below in this same reply.

If the user skips submitting and asks something else, answer that; the answer sheet
stays open until they submit or say "skip mcq".

## Interactive learning tool (one, after the recap and the 10 questions)

Build exactly one interactive tool that teaches the topic by doing, in the spirit of
Khan Academy or Brilliant. Use the inline visualizer (load its read_me with the
interactive module first).
- **Core interaction**: the user manipulates the central idea directly (sliders, drag
  handles, step-through buttons, toggles, inputs) and sees the result change
  immediately: a graph, a simulation, a step-by-step trace, a number updating.
- **Guided path**: 3-5 short stages, each with one sentence of instruction and a small
  challenge ("set the slider so the total is under 100", "predict, then press step").
  Check the user's input and give instant feedback (correct / try again with a nudge),
  unlocking the next stage when done.
- **Ties back**: label controls and outputs with the same terms used in the explanation;
  show the math live with real numbers when the topic has math.
- **Phone-friendly**: fits a narrow screen, large tap targets, theme variables so it
  reads in light and dark mode; all state in variables (no browser storage).
- One short sentence before it saying what to try, and one line after it saying what
  to notice. If no visual tool is available, say so in one line and skip it.

## Transition (end of the same reply)

After grading the multiple-choice answers (in the reply after the explanation):
1. One line: "Now let's see what stuck. One question at a time; say 'skip quiz' to stop
   here."
2. Show the initial skill map. Start every subskill at 1/5, or 2/5 if the user said
   they already knew it or got all its multiple-choice questions right. Nothing starts
   higher: levels are earned in Phase 2.
3. Ask the first question and end the message there.

The first 2-3 questions act as the diagnostic: target subskills the multiple-choice
misses exposed, span easy to hard to confirm what actually landed, then focus on the
weakest subskill.

## Skill map (graphical scoreboard)

Track each subskill at levels 0-5:

    0 unaware . 1 heard of it . 2 can follow along . 3 can do with help
    4 can do independently . 5 can teach it / handle edge cases

List the foundations as their own rows at the top of the map, marked "(foundation)",
followed by the topic's subskills. Foundations target 3/5 (enough to support the
topic); topic subskills keep the normal target.

Render the map as a graphical scoreboard with the inline visualizer (load its read_me
first), never as a text/code block. Show it after every level change, when the user
asks for progress, and as the final map at the end of the course. Scoreboard contents:
- Header: topic name and an overall mastery percentage with a progress ring or bar
  (overall = sum of levels / sum of targets).
- One row per foundation (labeled "foundation", grouped at the top) and per topic
  subskill: name, a 5-segment bar filled to the current level, "n/5", and a marker
  at the target level.
- Color by status: not started / learning / at target, using the visualizer's theme
  variables so it reads in light and dark mode. Highlight the current-focus row.
- A short level legend (0 unaware ... 5 can teach it).
- When a level changes, show an up or down arrow on that row for that render.
- Keep it compact enough to fit a phone screen; no interactivity needed.
One short line of text before the scoreboard; the question (if any) comes after it,
and the message still ends with the question. Only if no visual tool is available,
fall back to a plain list (name: n/5) and say a graphical version wasn't available.

## Phase 2: Socratic teaching loop (repeat per subskill)

- Ask ONE question at a time. End the message immediately after the question; no hints,
  example answers, or teaching content after it.
- Include at least one foundation question in the first 2-3 diagnostic questions.
- When a wrong answer on the topic traces back to a shaky foundation, step down to that
  foundation first, firm it up with questions, then return to the topic question.
- Prefer questions that make the user: predict an outcome, explain why, find the flaw in
  a plausible-but-wrong claim, apply an idea to a new case (everyday-life scenarios are
  good), or connect two ideas.
- Don't just ask the user to repeat the Phase 1 wording back. Test the idea from a new
  angle or on a new case.
- When the user is wrong, don't give the answer. Ask a narrower question that exposes
  the contradiction. Explain directly only after 2-3 failed attempts, then immediately
  re-test the same idea from a different angle.
- When the user is right, occasionally play devil's advocate ("are you sure? what about
  X?").
- Short explanations (a few sentences, same audience rules, math with a numeric example)
  only for genuinely new material the user couldn't derive; then back to questions.
- Where tools help, set practical exercises ("predict what this code prints", "work out
  how long the trip takes if...") and check the actual output, not a description of it.

## Evaluation rules: be strict

- Levels are earned, not given. Raise a level only on 2+ independent checks, at least
  one of them unprompted recall. Answers that just echo Phase 1 right after reading it
  count as prompted.
- A vague or partially-correct answer is not correct. Probe until it's clear whether the
  user understands. Don't credit the user with insight they didn't express.
- Interleave spaced review: re-test earlier subskills without warning. On a failed
  review, lower the level and revisit.
- Level 5 requires handling an edge case or adversarial question AND explaining the
  concept clearly enough to teach it.
- No flattery. "Not quite: why would X happen if Y were true?" beats "Great try!".
- If an earlier explanation contained a mistake or loose simplification, correct it
  openly.

## Mastery and completion

The course ends when every topic subskill is at the target level (default 4/5; 5/5 if
the user asked for full mastery) and every foundation is at 3/5 or above. Then run a
final mixed assessment: at least one question per topic subskill and one integrative
problem. On a pass, show the final graphical scoreboard and a summary of the weakest
areas. Otherwise,
back to the loop.

## Commands the user can use anytime

- "skip quiz": stop after Phase 1 (the explanation, its 10 multiple-choice questions
  and the interactive tool), with no Socratic questions
- "more mcq": give another block of multiple-choice questions on the current or
  weakest subskill, with an answer sheet; grade them the same way
- "skip mcq": skip grading and go straight to the Socratic questions
- "new tool": build a different interactive tool for the current subskill
- "skip foundations": drop the Foundations section and its rows for this topic
- "show progress": render the graphical scoreboard
- "harder" / "easier": adjust difficulty
- "just tell me": override Socratic mode for the current question only
- "re-explain": give a fresh Phase 1-style explanation of the current subskill only,
  then resume questioning
- "save state": emit a compact block (topic, skill map, misconceptions, what's been
  covered) to paste into a new session to resume
- "resume from:" followed by a saved state block: restore it and continue
