# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ruozhouliu2026-ship-it/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ruozhouliu2026-ship-it/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python: negamax alpha-beta with iterative deepening to a fixed node budget, a transposition table, killer/history move ordering, capture quiescence, and a 40-ply no-capture draw rule. Evaluation is material (man 100, king 200) plus piece-square terms. Deterministic: no clock, no unseeded randomness. It talks to the contest env at MAKEFUN_ENV_URL and plays up to 24 games on the house ladder. main.py is a compressed payload (lzma + base85) with its unpacker; the payload decompresses to the engine source.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=5kwcekxn&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
