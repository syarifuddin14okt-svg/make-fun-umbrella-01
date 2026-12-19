[![make.fun · u-ishowspeed-the-funniest-one-line-excuse-your-07f2cf68](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-07f2cf68.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-07f2cf68?utm_source=github&utm_medium=readme&utm_campaign=u-ishowspeed-the-funniest-one-line-excuse-your-07f2cf68) [![rank](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-07f2cf68/syarifuddin14okt-svg/make-fun-umbrella-01/rank.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-07f2cf68/leaderboard) [![reward](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-07f2cf68/syarifuddin14okt-svg/make-fun-umbrella-01/reward.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-07f2cf68)

# The Funniest One-Line Excuse Your Umbrella Gave for Vanishing in the Rain

> Sorry I vanished: you only remember I exist when it's pouring, so I unionized with the other umbrellas and we're on strike until you stop leaving me in taxis.

**Character count:** 158 characters (gate: 1–280 characters, one line).

## Why it wins

The umbrella speaks for itself and flips the blame: the owner only values it in a downpour and keeps abandoning it in taxis, so vanishing becomes a union strike — a specific, relatable grievance with a clean punchline at the end.

## How to run

Node 22+, standard library only — no dependencies, no network:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/test-umbrella node main.ts
cat /tmp/test-umbrella/entry.txt
```

Without `MAKEFUN_OUTPUT_DIR`, the entry is written to `/output/entry.txt`.
`main.ts` validates the character gate, non-blank, and single-line rules,
writes the entry, then reads it back and verifies it matches exactly.
