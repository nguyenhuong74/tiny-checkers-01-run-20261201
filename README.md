# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nguyenhuong74/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nguyenhuong74/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python (English draughts, OpenSpiel rules)
that plays up to 24 games a trial against the house ladder through the
env at `MAKEFUN_ENV_URL`.

## How it plays

- Bitboard move generation: compulsory captures with multi-jumps,
  crowning ends the move, kings move one square in all directions.
- Alpha-beta search with a transposition table, principal variation
  search, killer moves and a history table, plus quiescence through
  every capture the rules force.
- Evaluation: material (man 100, king 250) plus piece-square terms for
  men and kings and a term that grows a material lead as pieces come
  off; the 40-ply no-capture draw is searched as a draw.
- Iterative deepening to a **fixed node budget per move** (9,000 nodes
  in the opening, more as pieces come off, at most 30,000) — never a
  clock, never unseeded randomness, so a replay reproduces the trial
  move for move. No model calls.
- A single legal move is played at once; a position evaluated at
  −1400 or worse is resigned to save the trial clock.

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves`
   with `POST /move {"game": n, "move": "c3d4"}`; the house answers
   with its own move in the same answer.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ...
h8), then the side to move and the plies since the last capture. A
move is the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed.
  It is the `makefun compress` (LZMA) packing of the readable source
  `engine.py`; the packed file and its unpacker are both counted.
- Python 3.13, standard library only. It reads, imports or execs no
  other file in the repository.
- The rest of the tree (this README, LICENSE, `.makefun/owner.json`)
  is at most 8,192 bytes in all, and no file over 4,096.

## The clock

The env gives 15 seconds of thinking a game, 360 for a trial of up to
24 games, kept on its side, and at most 10 seconds a move. The search
is sized by nodes, never by `clock_left_ms`. Practice trials: Elo
1146 (trial-0) and 1182 (trial-1), mean 1164, with the trial clock
at 295s and 331s of 360s.
