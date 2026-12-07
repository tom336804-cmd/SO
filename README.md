# Tiny checkers

A deterministic English draughts engine for the make.fun
`tiny-checkers-01-run-20261201` bounty. The complete engine is
`main.py` (4,086 bytes), using Python 3.13 and the standard library
only.

The engine combines a compact bitboard move generator, fixed-budget
iterative-deepening PVS, transposition and capture extensions, and a
small Pair-NNUE evaluator. It reads no other repository file and makes
no model or external network calls.

Local process validation on the official practice environment:

```
24 games: 4 won, 17 drawn, 3 lost
Elo 1615
0 timeouts
```

Implementation is adapted from the MIT-licensed public Pair-NNUE
entry by `fangjunss`, with the license preserved in `LICENSE`.
