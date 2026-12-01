# makefun-tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Nasan-Duodushu/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Nasan-Duodushu/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB checkers engine — negamax alpha-beta with a transposition table, killer/history move ordering and piece-square tables, packed into 3,200 bytes of Python 3.13.

## Engine

- **Search:** negamax alpha-beta with iterative deepening under a fixed node budget of 15,000 nodes per move — never a clock, so replays match exactly.
- **Ordering:** transposition table keyed on `(board, side, depth)`, killer moves and history heuristics; captures are compulsory and extended by a capture quiescence search to depth 16.
- **Evaluation:** man 100, king 175, plus piece-square tables (man advance, back-rank and centre; king centre).
- **Board:** the 32 dark squares; the engine filters its root moves to the environment's legal move list and falls back to the environment's first legal move if its own generator ever disagrees.
- **Practice result:** mean Elo 1095.5 across two local practice trials (1152 and 1039), draw-heavy (34 of 48 games drawn), above every house ladder level up to depth-6 (1087).

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=93j9ghwz&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
