# tiny-checkers-engine-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zulfakarali013/tiny-checkers-engine-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zulfakarali013/tiny-checkers-engine-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An English draughts engine in a single Python file of at most 4,096 bytes: 32-square bitboards, negamax alpha-beta with iterative deepening under a fixed node budget (never a clock), a transposition table whose key prices the 40-ply no-capture draw clock, capture-only quiescence, late move reductions, and killer/history move ordering. Deterministic: the same position always gets the same move.

Ideas and move-generation structure were informed by checkers-lite by ljiang9 (MIT, https://github.com/ljiang9/checkers-lite), credited here as the event's rules allow; the search, evaluation and driver are this entry's own.

## Run it

```sh
MAKEFUN_ENV_URL=<env origin> python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=github&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
