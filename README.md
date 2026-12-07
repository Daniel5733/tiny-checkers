# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Daniel5733/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Daniel5733/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python. Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python, 1 December 2026" bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201

Bitboard move generation, alpha-beta with iterative deepening to a fixed node budget, a transposition table, killer and history ordering, capture extension and a hand-tuned evaluation. `main.py` is packed with the make.fun kit compressor (`makefun compress`).

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

## Scores

Local practice-trial Elo (house key varies per run):

| version | Elo |
|---|---|
| v0 first search | 1255 (grade-local, trial-0) |
| v2 faster, TT fixes, LMR (12M nodes) | 1323 (trial-0), 1317 (trial-1) |
| v3 8M-node bank (submitted build) | 1362 (grade-local, trial-0, replay matched) |
| baseline stand-in (depth 7, our port of the description) | 847 (trial-0) |

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
