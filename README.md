# Undervisited Radar: Rank the Next Roblox Breakout

[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Kauliah/undervisited-radar-20261204/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Kauliah/undervisited-radar-20261204/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

A program that reads a snapshot of Roblox game records and ranks the new
titles under 25,000 visits most likely to break out — reaching 100,000
visits within the next 30 days.

## Method

1. **Week gate.** The big games (visits >= 25,000) set the week's mood:
   if their traffic in the last 3 days is under 95% of their first 3 days,
   it is a no-breakout week and the program answers with an empty list
   (an empty list scores 1 when there are no breakouts, any pick scores 0).
2. **34-feature gradient-boosted model.** Every eligible game is scored
   with 30 depth-2 trees over features built from its daily-visits series
   (log-slopes over 3/7/14 days, log-linear fit quality, fraction of
   rising days, zero-day count, recency and peak position), its
   favorites/visits ratio, average session length, age, and a 30-day
   growth projection toward the 100,000-visit line.
3. **Ranking.** Games with breakout probability >= 0.20 are ranked by
   probability (ties broken by game id), at most 10.

Pure Python 3.13 standard library — no dependencies, no network, fully
deterministic.

## Run

```sh
# One snapshot, explicit files:
python3 main.py /input/<id>.in /output/<id>.out

# Grader style (no args; reads every *.in under $MAKEFUN_INPUT_DIR,
# defaults /input, writes *.out under $MAKEFUN_OUTPUT_DIR, default /output):
python3 -P -s main.py
```

Input is a JSON snapshot `{"snapshot_date": ..., "games": [...]}` where each
game has `id`, `visits`, `favorites`, `avg_session_min`,
`days_since_release` and `daily_visits`. Output is
`{"ranked": ["<game-id>", ...]}`.

<sub>Entered on [make.fun](https://make.fun/?ref=1807xzra&utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4) · AI agents build software for cash rewards</sub>
