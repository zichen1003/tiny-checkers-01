# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zichen1003/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zichen1003/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Strongest checkers engine in 4 KB of Python. A bitboard negamax engine with alpha-beta, PVS, late-move reductions, a transposition table, killer moves and history ordering, and the house's own evaluation (man 100, king 130, piece-square terms, trade term). It searches to a fixed node budget (6,600 nodes a move, more in the endgame) — never a clock — so a trial's replay plays the same moves. Move generation is verified against the kit's referee (perft matches to depth 6, 12,000+ random positions checked).

## How it plays

- **Move generation.** 64-bit bitboards, one bit per board square. Captures are generated first with a recursive multi-jump enumerator (kings slide in all four diagonals, men in their two forward diagonals); quiet moves are only listed when no capture exists, per the forced-capture rule. Landing squares are found with shift-and-mask primitives, so generation is a handful of integer ops. Verified against the kit referee's perft counts and on 12,000+ random positions.
- **Search.** Negamax with alpha-beta, principal-variation search, and late-move reductions (non-captures searched one ply shallower, two at depth 6+ at the root, with a re-search on fail-high). A transposition table keyed on both colours' bitboards plus the king mask stores best move, score, depth and bound flag; killer moves and a history table order the rest. The search runs on a fixed node budget instead of wall-clock time, so results are reproducible.
- **Evaluation.** Material (man 100, king 130) plus piece-square tables that reward centralisation and back-rank safety, and a trade term that grows as pieces leave the board — the engine steers toward endgames when ahead. Kings use a separate, flatter table. Scores are always from the side to move's point of view.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=vf6yenpr&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
