# Explain Tutor

**A Claude skill that teaches you a topic properly, instead of just telling you about it.**

Ask Claude about almost anything, such as compound interest, how noise-cancelling headphones work, or what a mortgage rate really means, and you'll usually get a good answer. A week later you've probably forgotten it. Explain Tutor turns that answer into a short lesson: it explains the idea from the basics up, gives you practice questions and something to play with, and then coaches you with questions until you can explain it yourself.

You type:

```
/explain-tutor how compound interest works
```

and Claude takes it from there.

## What happens in a session

**1. An explanation from the ground up.**
It assumes you've forgotten most of your school math and only everyday arithmetic is fresh. It starts with the big picture in plain words, then climbs a "refresher ladder" of the background ideas you need, one rung at a time (percentages, say, before interest rates). Every term is explained before it's used. Equations are built from a real example with numbers, with every step shown. It ends with worked examples, common mistakes, a recap and a mini glossary.

**Ten practice questions are woven in, with tap-to-reveal answers.**
Each small set follows the section it practices. Try one, then tap "Show answer" to see the answer and how to get there. They aren't graded, so just reveal one if you're stuck.

**2. A hands-on tool, in the style of Khan Academy or Brilliant.**
Claude builds one small interactive tool for the topic: sliders, buttons and a live chart, with three to five short challenges ("double your money in 12 years or less"). It tells you right away whether you got it and nudges you if you didn't.

**3. One-on-one tutoring, one question at a time.**
The first reply ends with a question. Claude waits for your answer and builds on it; tell it which practice questions tripped you up and it starts there. When you're wrong it asks a smaller question that shows where your reasoning slipped, and explains directly after two misses or as soon as you say you've forgotten something. If the trouble is a shaky basic, it steps back down the ladder and re-teaches that first. A progress chart tracks each part of the topic on a 0 to 5 scale, and you only move up a level by answering correctly more than once, including at least once without a hint. It finishes with a final mixed test once every part is at the target level.

You can stop after any step. The explanation, practice questions and tool are useful on their own.

## Two examples

Each example has more detail in its own folder. In Claude these appear inline in the chat; the screenshots here were made from tools written exactly as the skill instructs and drawn in a page styled like Claude's chat.

### Example 1: How compound interest works

[`examples/compound-interest`](examples/compound-interest/)

The hands-on tool. Drag the deposit, rate and years sliders and watch "interest on the deposit" (gray) fall behind "interest on the growing balance" (green). Here the learner has just found that at 6% money doubles in exactly 12 years, which is what the "rule of 72" predicts (72 ÷ 6 = 12).

![Compound interest interactive tool with sliders, three running totals, a growth chart and a passed challenge](examples/compound-interest/interactive-tool.png)

The progress chart during tutoring. Each row is one part of the topic. The bars fill as you earn levels, the black tick marks the target, and the highlighted row is what Claude is working on next.

![Progress chart for compound interest showing 58% overall mastery](examples/compound-interest/skill-map.png)

### Example 2: How noise-cancelling headphones work

[`examples/noise-cancelling`](examples/noise-cancelling/)

The hands-on tool. The headphones play an upside-down copy of outside sound so the two cancel out. You control the copy's volume and how late it arrives. Here the learner has found that a 0.4 millisecond delay still removes most of a low engine hum (25% gets through). The next challenge shows that the same delay makes a 1,000 Hz voice louder, which is why noise-cancelling headphones silence planes better than people.

![Noise cancelling interactive tool with three waves: outside sound, anti-noise, and what you hear](examples/noise-cancelling/interactive-tool.png)

## Install

**Claude app or claude.ai.** Download `explain-tutor.zip` from the [latest release](https://github.com/wildwoodai/explain-tutor/releases/latest). In Claude, open Settings, find Skills, and upload the zip. The hands-on tool, tap-to-reveal questions and progress chart appear wherever Claude can show interactive visuals in the chat.

**Claude Code.** Add this repo as a plugin marketplace and install the plugin:

```
/plugin marketplace add wildwoodai/explain-tutor
/plugin install explain-tutor@explain-tutor
```

Or copy the `skills/explain-tutor` folder into `~/.claude/skills/`.

Where Claude can't show interactive visuals (Claude Code in a terminal, for example), the skill still works: the practice questions are written out with their answers listed at the end of each section, the hands-on tool is skipped, and progress is shown as a plain list.

## Using it

Start with `/explain-tutor` and a topic, or ask Claude to "teach me X properly". Then, at any point, you can say:

| Say | What happens |
|---|---|
| `skip quiz` | Stop after the explanation, practice questions and tool; no tutoring |
| `more practice` | Another set of tap-to-reveal questions on your weakest area |
| `what's X?` | Explain a term from scratch, then carry on |
| `go back a step` | Re-teach the idea just below the current one, then carry on |
| `new tool` | A different hands-on tool for what you're working on |
| `skip foundations` | Leave out the refresher ladder |
| `show progress` | Show the progress chart |
| `harder` / `easier` | Change the difficulty |
| `just tell me` | Get the answer to the current question straight away |
| `re-explain` | A fresh explanation of the part you're stuck on |
| `save state` | Get a short block of text you can paste into a new chat to pick up where you left off |
| `resume from:` + that block | Pick up where you left off |

## Credits

The tutoring half of this skill (the 0 to 5 progress levels, one question at a time, the strict rules for earning a level, surprise review questions, the final test, and the `show progress`, `harder`/`easier`, `just tell me`, `save state` and `resume from:` commands) comes from **Jane Street's [`socratic-tutor`](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) skill** in [janestreet/agent_skills](https://github.com/janestreet/agent_skills), released under the MIT License. Thank you to Jane Street for publishing it.

Explain Tutor adds the explanation that comes first, the refresher ladder, the ten tap-to-reveal practice questions, the hands-on interactive tool, the visual progress chart in place of a text one, and the `skip quiz`, `more practice`, `what's X?`, `go back a step`, `new tool`, `skip foundations` and `re-explain` commands. Jane Street's copyright and license notice is kept in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

[MIT](LICENSE).
