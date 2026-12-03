# Tiny Checkers Engine (4 KB Python)

![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/xingj1987/tiny-checkers/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/xingj1987/tiny-checkers/reward.svg)

make.fun bounty entry: https://make.fun/c/tiny-checkers-01-run-20261201

`main.py` (<= 4,096 bytes, Python 3.13 stdlib only) is the whole engine.
It plays the env at `MAKEFUN_ENV_URL`: `POST /game` serves the game in
play, `POST /move` plays a move from the env's `legal_moves`, and it
exits when the env answers `{"status": "done"}`.

Engine: negamax alpha-beta + PVS, late-move reduction, capture
extensions/quiescence, Zobrist TT, killer/history ordering, make/unmake
with incremental evaluation. Fixed node budget — never a clock — so
replays match; 40-ply/400-ply draws modelled. Source ships as a zlib
payload (allowed); see BUILD-LOG.md for tests.
