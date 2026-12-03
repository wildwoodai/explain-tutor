# Example: how compound interest works

```
/explain-tutor how compound interest works
```

## What Claude's first reply covers

- **The short version:** a savings account pays interest on your interest, so the balance grows faster every year; a loan does the same thing against you.
- **Background refresher:** percentages (5% of $1,000 is $50) and exponents (1.05 × 1.05 × 1.05 is written 1.05³ and equals about 1.158).
- **Why it matters:** two people each save $1,000. One account pays 5% on the original $1,000 only; the other pays 5% on whatever is in the account. After 30 years the first has $2,500 and the second $4,322.
- **How it works:** balance = deposit × (1 + rate)^years, worked through year by year, then the "rule of 72" shortcut: 72 ÷ rate = years to double.
- **The catches:** fees and inflation compound too; a 1% yearly fee on a 6% return costs about a quarter of the final balance over 30 years.
- **Ten multiple-choice questions** spread through the explanation, from "Which account earns interest on its interest?" to "Your loan's rate doubles from 4% to 8%. Roughly how much sooner does the balance double if you pay nothing?"

## The hands-on tool

Three sliders (deposit, yearly rate, years), three running totals, the formula with your numbers filled in, and a chart of both kinds of interest. Four challenges unlock in order:

1. Set years to 1 and compare the two totals. (They're identical: interest on interest needs time.)
2. Double your deposit in 12 years or less.
3. At 6%, find the first year the balance passes double. (Year 12, as the rule of 72 predicts.)
4. Make the interest on interest bigger than the deposit itself.

![Compound interest interactive tool after passing challenge 3](interactive-tool.png)

## The answer sheet

All ten answered and sent. Claude's next message starts with a score such as "7/10", explains each miss, and uses the misses to decide where tutoring begins.

![Answer sheet with all ten answers sent to Claude](answer-sheet.png)

## Tutoring and the progress chart

Each part of the topic gets a row. Background topics such as percentages are marked "foundation" and only need to reach 3 out of 5; the topic's own parts aim for 4. The arrow shows a level just earned, and the highlighted row is the next focus.

![Progress chart with seven rows and 58% overall mastery](skill-map.png)
