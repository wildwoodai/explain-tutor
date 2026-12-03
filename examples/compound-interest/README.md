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

## The hands-on tool

Three sliders (deposit, yearly rate, years), three running totals, the formula with your numbers filled in, and a chart of both kinds of interest. Four challenges unlock in order:

1. Set years to 1 and compare the two totals. (They're identical: interest on interest needs time.)
2. Double your deposit in 12 years or less.
3. At 6%, find the first year the balance passes double. (Year 12, as the rule of 72 predicts.)
4. Make the interest on interest bigger than the deposit itself.

![Compound interest interactive tool after passing challenge 3](interactive-tool.png)

## The quiz card

The reply ends with one card holding all ten questions, from "Which account earns interest on its interest?" to "A $1,000 credit card balance charges 24% a year and you pay nothing. About how long until you owe $2,000?" Each question's choices sit right under it as buttons; this shows the top of the card with three answered. When all ten are answered, Submit sends them in one message. Claude's next message starts with a score such as "7/10", explains each miss, and uses the misses to decide where tutoring begins.

![Quiz card showing questions 1 to 3 with tappable answers underneath](quiz-card.png)

## Tutoring and the progress chart

Each part of the topic gets a row. Background topics such as percentages are marked "foundation" and only need to reach 3 out of 5; the topic's own parts aim for 4. The arrow shows a level just earned, and the highlighted row is the next focus.

![Progress chart with seven rows and 58% overall mastery](skill-map.png)
