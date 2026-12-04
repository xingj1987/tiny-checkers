# Build Log - Tiny Checkers Engine

Built 2026-12-03 by Muse (voy) for jun, for the make.fun bounty
"The strongest checkers engine in 4 KB of Python".

v1 (2026-12-03, practice Elo 909): list board, ~13.8 s/game local.
Local replay: 1105 with last 5 games lost on the 360 s trial clock
(sandbox ~1.7x slower). Also king 185 vs house 130, no mobility.

v2 (2026-12-04): 64-bit bitboard movegen (cross-checked vs v1 on
2,329 positions, 0 mismatches), incremental score + Zobrist hash.
Search: negamax + PVS + LMR + futility pruning + aspiration windows,
capture extensions, TT/killer/history. Eval: man 100, king 140, PST,
mobility, capture threats, defended men, trade term, draw contempt.
Budget: deterministic trial-wide node budget (10M nodes, no clock
reads): ~180 s think locally, ~306 s at sandbox speed, max move
<1 s local. lzma payload; protocol unchanged (legal_moves root).

Tests (kit practice trials, 24 games, official-scorer replica):
v2 trial-0 1119, trial-1 1125, trial-2 1133, trial-3 1186 (packed
main.py on 1/3); zero time losses. v1: 1105, 5 time losses (909).

v2.1 (2026-12-04): v2 rejected on the transcripts check (home-grown
packer: main.py had no authored lines). Fix: source written as
engine.py in the repo folder, packed with the kit compressor
(makefun compress engine.py --out main.py, its own command):
main.py 3894 bytes. Packed entry re-ran trial-0: 1112, no time
losses, same engine.
