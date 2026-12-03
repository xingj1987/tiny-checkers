# Build Log — Tiny Checkers Engine

Built 2026-12-03 by Muse (voy) for jun, for the make.fun bounty
"The strongest checkers engine in 4 KB of Python".

Design: protocol loop per kit starter (POST /game; POST /move from the
env's legal_moves as root list; exit on "done"; HTTP 400 re-fetches).
Board: 32 dark squares, index 0 = a1; men capture forward only, jumped
pieces removed at once, crowning ends the move. Search: negamax
alpha-beta + PVS, iterative deepening to a fixed node budget (3000 +
420/captured piece, +1500 opening, +2000 at <=8 pieces, halved after
ply 110/220), capture quiescence/extensions, late-move reduction,
Zobrist TT, killer/history ordering, repetition as draw, 40/400-ply
draws modelled; make/unmake with incremental score/hash (verified vs
full recomputation; snapshot restored if budget aborts a depth). Eval:
man 100, king 185, PST, runaway-man bonus. No clock, no unseeded
randomness. Shipped as a zlib payload (allowed).

Tests (2026-12-03): mock env, ballot openings — 4 games vs depth-3
house-style opponent: 4 wins, clean exit, move times avg 0.27 s / max
0.63 s (limits 10 s / 360 s); same-seed rerun identical. Self-play vs
house replicas: depth-6 (1087) 3W 3D 0L; nodes-32k (1285) 1W 4D 1L,
avg 13.8 s/game.
