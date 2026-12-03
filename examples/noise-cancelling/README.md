# Example: how noise-cancelling headphones work

```
/explain-tutor how do noise-cancelling headphones work
```

## What Claude's first reply covers

- **The short version:** a microphone hears the outside sound, and the headphones play an upside-down copy of it. Where a peak meets a dip, the two cancel.
- **Background refresher:** sound as a wave (air pressure going up and down), and frequency (a 100 Hz hum goes up and down 100 times a second, so one wave lasts 10 milliseconds).
- **Why it matters:** on a plane, the engine drone is loud enough that you turn your music up to dangerous levels just to hear it.
- **How it works:** microphone, then a chip that flips the wave, then the speaker, all within a fraction of a millisecond. Adding the two waves together leaves little behind, but only if they line up.
- **The catches:** the copy always arrives slightly late. For slow, steady sounds that's a tiny slip; for fast or sudden sounds (voices, a dropped plate) it's a big one, so those leak through. That's also why the ear cushions still matter.
- **Ten multiple-choice questions** spread through the explanation, from "What does the anti-noise wave look like compared with the outside sound?" to "A cafe has a coffee grinder and people chatting. Which will the headphones remove better, and why?"

## The hands-on tool

Pick the outside sound (a 100 Hz engine hum or a 1,000 Hz voice), then set the anti-noise volume and its delay. Three waves show the outside sound, the anti-noise and what reaches your ear, with a live percentage of how much gets through. Four challenges unlock in order:

1. At 100% volume and no delay, how much is left? (Nothing: perfect cancellation.)
2. Use the voice with a 0.5 ms delay. (It gets twice as loud: half a wave late, the peaks line up.)
3. With the hum, find the longest delay that keeps the leftover under 30%. (0.4 ms lets 25% through.)
4. Keep that delay and switch to the voice. (190%: the same delay is a much bigger slice of a shorter wave.)

![Noise cancelling interactive tool after passing challenge 3](interactive-tool.png)

## The answer sheet

Seven of ten picked. The send button stays off and the sheet counts down what's left, so nothing gets graded by accident. You can also type answers instead, such as `1C 2A 3B`.

![Answer sheet with seven answers picked and three left](answer-sheet.png)
