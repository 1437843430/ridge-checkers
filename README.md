# Ridge Checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/1437843430/ridge-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/1437843430/ridge-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4KB Python checkers engine for the [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201) bounty
`tiny-checkers-01-run-20261201` — the strongest checkers engine in
4 KB of Python (OpenSpiel 8x8 English draughts).

## How it plays

- 32-bit bitboards, kept from the side-to-move's view and rotated
  180 degrees after every move, so forward is always +rank.
- Fixed-node iterative-deepening PVS (14,000 nodes/move) with
  aspiration windows, a transposition table, killer moves, history
  ordering, reverse futility pruning and late move reductions.
- Captures are compulsory; quiescence searches through forced
  captures so a leaf is never a position with a capture to make.
- Evaluation: material (man 100, king 165), piece-square tables,
  mobility, back-rank guard, and endgame king herding away from the
  double corner. Scores taper toward a draw as the 40-ply limit nears.
- Deterministic: fixed node budget, no clock, no randomness.

`main.py` is a `makefun compress` (LZMA) packing of the readable
source, written from scratch for this entry. It only uses the Python
standard library and talks to the game server over HTTP.

## Local results

Self-play and practice trials, measured with the kit's own server
and scorer before submitting:

- vs the kit starter: 20-0-0 (433 moves, ~82 ms/move).
- vs a depth-4 alpha-beta opponent: 17-3-0 (936 moves).
- Practice Trial 0: Elo 1282 (3 won, 16 drawn, 5 lost).
- Practice Trial 1: Elo 1221 (3 won, 14 drawn, 7 lost).
- Determinism and unpack equivalence: 20/20 positions identical.

## License

MIT. See LICENSE.
