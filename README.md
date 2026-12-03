# Tiny Checkers Engine — 4 KB Python

[![make.fun competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/RelaxBae/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/RelaxBae/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

An English draughts (8x8 checkers) engine in a single `main.py` of
3,327 bytes, built for the make.fun bounty
[The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## The engine

- Bitboard negamax search with alpha-beta pruning and PVS.
- Transposition table, two killer moves per ply, history ordering,
  capture extensions (a leaf is never a position with a capture due).
- Evaluation: material, piece-square tables, centre and back-rank
  terms, king endgame growth, step mobility.
- Fully deterministic: fixed node budgets per game phase (19k/23k/38k)
  with a cost-prediction stop. No clock reads, no randomness — a trial
  replays move for move.

## How it plays

`main.py` is the whole engine (Python 3.13, standard library only). It
talks to the trial env: `POST /game` serves the game in play; while the
status is `your_move` it answers one of the `legal_moves` with
`POST /move`; when the env answers `{"status": "done"}` the trial is
over and it exits.

## License

MIT — see `LICENSE`.
