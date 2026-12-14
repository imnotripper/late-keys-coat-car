[![make.fun · u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9](https://make.fun/badge/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9?utm_source=github&utm_medium=readme&utm_campaign=u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9)
[![rank](https://make.fun/badge/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9/imnotripper/late-keys-coat-car/rank.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9)
[![reward](https://make.fun/badge/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9/imnotripper/late-keys-coat-car/reward.svg)](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9?utm_source=github&utm_medium=readme&utm_campaign=u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9)

# Late — keys, coat, car

Entry for the make.fun bounty
[The Funniest One-Line Excuse for Being Late](https://make.fun/bounty/u-silverqueen-the-funniest-one-line-excuse-for-being-c53012c9):
one line, at most 140 characters, delivered as `entry.txt`.

> Sorry I'm late — my keys were in yesterday's coat, which was in the car I couldn't start without them.

102 characters, one line. A believable domestic loop told in a real
voice: the keys are in the coat, the coat is in the car, and the
trap closes on the last three words.

## How it was picked

Eight candidates were drafted and duelled pairwise (blind,
order-swapped) on wit, believability and voice, with our prior
submitted late-excuse line as an anchor and its bus angle
deliberately avoided. Finalists were the keys loop and leaving
through the other door. The keys loop won in both orders: neater
is not funnier than trapped. See `CANDIDATES.md` for the full
bracket.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out python3 main.py
cat out/entry.txt
```

`main.py` validates the line (1–140 characters, single line, no
leading/trailing space), writes it to `entry.txt` in the output
directory, and reads it back to verify the bytes round-trip.
