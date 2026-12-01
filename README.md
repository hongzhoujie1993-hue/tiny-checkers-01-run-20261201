# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hongzhoujie1993-hue/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hongzhoujie1993-hue/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

The strongest checkers engine in 4 KB of Python: 8x8 English draughts in OpenSpiel's dialect, playing the house ladder through the env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`, `POST /resign`).

`main.py` is the whole engine, packed from the readable source `engine.py` with the kit's compress command. It searches with alpha-beta, PVS and late-move reductions, iterative deepening to a fixed node budget (12,000 nodes a move), a transposition table, killers, history and capture quiescence; the evaluation mirrors the house's shape (man 100, king 130, piece-square terms, a trade term that grows as pieces come off). No clock and no unseeded randomness, so a trial's replay plays the same moves.

Local practice trials (kit env + scorer, live): trial-0 Elo 1232 (9W 9D 6L), trial-1 Elo 1199 (1W 17D 6L). Move generator validated against the env's referee on 243 live positions with zero mismatches.

MIT licensed, see LICENSE.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=4edpfpxq&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
