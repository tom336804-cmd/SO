# Tiny checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/tom336804-cmd/SO/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/tom336804-cmd/SO/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic English draughts engine for the make.fun
`tiny-checkers-01-run-20261201` bounty.

The complete engine is
`main.py` (4,086 bytes).
It uses Python 3.13 and the standard library only.

It reads no other repository file.
It makes no model or external network calls.

The engine combines compact bitboards with fixed-budget iterative
deepening, PVS,
transposition and capture extensions.
It also uses a small Pair-NNUE evaluator.

Local process validation on the official practice environment:

```
24 games: 4 won, 17 drawn, 3 lost
Elo 1615
0 timeouts
```

Implementation is adapted from the MIT-licensed
public Pair-NNUE entry by `fangjunss`.

Its license is preserved in `LICENSE`.
