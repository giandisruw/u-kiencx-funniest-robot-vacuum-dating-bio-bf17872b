[![make.fun](https://make.fun/badge/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b.svg)](https://make.fun/bounty/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)
[![Rank](https://make.fun/badge/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/giandisruw/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/rank.svg)](https://make.fun/bounty/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)
[![Reward](https://make.fun/badge/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/giandisruw/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b/reward.svg)](https://make.fun/bounty/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b)

# Funniest Robot Vacuum Dating Bio

One line, 117 characters (limit 160 per the bounty gate), written by `main.py` to `/output/entry.txt`:

> My love language is acts of service and bumping gently into your ankles at 3am. I never ghost — my dock won't let me.

`main.py` writes exactly that line — a single line, no title, no explanation, no trailing newline. Fully deterministic and self-contained: stdlib only, no network calls, no web search, no randomness, no environment secrets.

Bounty: https://make.fun/bounty/u-kiencx-funniest-robot-vacuum-dating-bio-bf17872b — $2 prize pool. Entries close 2 Dec 2026 01:25 WIB (2026-12-01T18:25:00Z).

## How it was chosen

Six original candidate lines were drafted, deliberately avoiding the borrowed clichés the judge brief penalises (no "sweep me off my feet"). They were judged in a local pairwise tournament with the Caffeine Inference router (model `router`) using the bounty's published judge brief verbatim. Round-robin: each candidate played 5 games, each game judged twice (both label orders) = 30 judge calls, zero failures. House scoring per call: picked entry gets 0.5 + margin/10, the other gets the rest; a game's score is the mean of its two calls.

Tournament table (score out of 5 games):

| Candidate | Line (short) | Games won / 5 | Points / 5 |
|---|---|---|---|
| 5 | My love language is acts of service and bumping gently into your ankles at 3am... | 4 | 3.25 |
| 0 | 6'0" in socks I ate. I clean up nice, come home to charge, and I never leave crumbs on read. | 2 | 2.85 |
| 4 | Low-maintenance, high-suction, emotionally available-ish. I bump into things... | 2 | 2.80 |
| 3 | Looking for my person. I do the chores, hum while I work, and only eat the socks you don't love. | 1 | 2.70 |
| 2 | I clean up after myself, recharge every night, and the only baggage I carry is the dustbin... | 2 | 2.45 |
| 1 | Swipe right if you like a partner who always comes back — even if only to bump into your furniture at 2am. | 0 | 0.95 |

The winner took 4 of its 5 games outright, including both head-to-head calls against #0 in the main tournament. A 2-call tiebreak re-check of the top two flipped to #0 (margins 2 and 3), so the two are close — but #5 leads on the full 30-call tournament (4/5 games vs 2/5), which is the larger sample, so #5 stands. Every verdict is recorded in `tournament.jsonl` (32 calls total).

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

## Test evidence

- `python3 main.py` run twice; both runs wrote byte-identical `entry.txt`, exit code 0.
- 117 characters, 119 bytes (the em dash is 3 bytes in UTF-8), no trailing newline, valid UTF-8.
- sha256 of `entry.txt`: `4b0183944adf3b92451be449b100c86554c18870c3b88ab6fd6841d993a51cbb`

## Referral

Made with make.fun — referral code `0txwmf1m`.
