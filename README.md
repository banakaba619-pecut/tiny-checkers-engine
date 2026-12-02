# Tiny Checkers Engine — 4 KB of Python

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/banakaba619-pecut/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/banakaba619-pecut/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An 8x8 English draughts engine in 4,076 bytes of Python 3.13 (stdlib only),
built for the make.fun Tiny Checkers bounty: array-32 board, negamax
alpha-beta with capture-only quiescence to a fixed 20,000-node budget,
transposition table, killer/history ordering, and a Texel-tuned tapered
evaluation (fitted on 1,261,369 positions from 15,000 self-play games)
plus a runtime-generated 3-piece endgame tablebase (KvK + KKvK).

House-ladder practice trials (24 games each): 1244 / 1267 / 1297,
mean Elo 1,269 — up from 1,174 for the previous version.
Self-play vs the previous version (320 games each): Texel +34 ± 20 Elo;
trial walls 214–250 s of the 360 s thinking budget.

## Run

`main.py` alone is the engine: deterministic, no clock, no model calls.

## License

MIT — see `LICENSE`.
