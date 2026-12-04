# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/albertolynn/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/albertolynn/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A one-file 8x8 English draughts engine in standard-library Python, under 4 KB. It generates moves on bitboards (compulsory captures with full multi-jump chains, crowning ends the move), then searches with negamax alpha-beta, a transposition table, killer moves, late-move reductions and quiescence through forced captures. Iterative deepening runs to a fixed node budget per move, with no clock and no unseeded randomness, so a trial replays move for move. It plays the contest env at `MAKEFUN_ENV_URL`, up to 24 games a trial against the house ladder.

`main.py` is the packed entry (written by the kit's `compress` from the readable source); it is the only file the engine reads.

## Local trials (kit env + official scorer, 24 games each)

Move ordering uses the transposition-table move, killer moves and a quiet-move history table (cutoff moves gain depth²), so the fixed 30,000-node budget searches the trapping lines deeper. Measured 2026-12-04 (trial-4): Elo 1110, 3 won / 14 drawn / 7 lost, all losses by no_moves, all draws by no_capture. Earlier trials scored Elo 1158 / 1113 / 1146 (trials 0–2) and 1096 for the same engine without the history table (trial-3B); a mobility term in the evaluation regressed to Elo 1061 and was reverted.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=h4bhmv08&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
