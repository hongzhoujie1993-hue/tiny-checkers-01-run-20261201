# tiny-checkers-01-run-20261201

The strongest checkers engine in 4 KB of Python: 8x8 English draughts in
OpenSpiel's dialect, playing the house ladder through the env at
`MAKEFUN_ENV_URL` (`POST /game`, `POST /move`, `POST /resign`).

`main.py` is the whole engine, packed from the readable source `engine.py`
(kept beside it, uncommitted) with the kit's compress command. It searches
with alpha-beta, PVS and late-move reductions, iterative deepening to a fixed
node budget (12,000 nodes a move), a transposition table, killers, history
and capture quiescence; the evaluation mirrors the house's shape (man 100,
king 130, piece-square terms, a trade term that grows as pieces come off).
No clock and no unseeded randomness, so a trial's replay plays the same moves.

Local practice trials (kit env + scorer, live): trial-0 Elo 1232 (9W 9D 6L),
trial-1 Elo 1199 (1W 17D 6L). Move generator validated against the env's
referee on 243 live positions with zero mismatches.

MIT licensed, see LICENSE.
