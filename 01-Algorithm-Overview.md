# Algorithm overview

Decision chain:

```
history/sequence -> opponent-model channels -> channel mixture -> exact BR -> difficulty/style/noise
                   (type / context /          (exponential           (36-state
                    uniform)                   likelihood weight)     value iteration)
```

## 1. Why the state has only 36 cells

The game is **perfect-information, simultaneous-move, and zero-sum**. The natural
representation is a five-tuple `(qa, qp, la, lp, r)`: both qi counts, both previous
moves, and the round number.

But:

- legality `get_valid_moves(qi)` does not depend on the previous move;
- `judge(a, b)` looks only at the current pair of moves;
- `next_qi(qi, move)` depends only on qi and the move.

So `la / lp / r` **do not affect the mechanics**; they only carry information about
how the opponent may play. Removing them leaves the 36 `(qa, qp)` states — this is
not a simplification but a complete state space.

The discarded variables are still useful: they are inputs to the opponent model
(see [02 Opponent model](02-Opponent-Model)). This is the design boundary:
**the mechanics layer is exact; the information layer is modelled.**

## 2. Exact best response

For a given opponent policy `mu(b|s)`, our optimal policy is a one-sided MDP:

```
Q(s,a) = sum_b mu(b|s) * [ J(a,b)  if terminal
                          gamma * V(s') otherwise ]
V(s)   = max_a Q(s,a)
```

36 states x 8 actions = 2304 Q values; value iteration converges in a few hundred
sweeps (measured p99 = 54). It is re-solved every round, with p99 5.5 ms for the
whole chain including opponent-model inference.

**Why exact instead of approximate:** the state space is small enough to recompute
every step. There is therefore no approximation error in the decision layer, and all
error can be attributed to the opponent model — the premise that makes the whole
evaluation methodology valid.

## 3. Three shaping terms (and why they cannot be changed casually)

Pure BR mirrors the opponent at qi-neutral states such as `(0,0)` and `(1,1)` and can
draw forever. Three shaping terms prevent this:

| Parameter | Default | Role | Measured red line |
|---|---|---|---|
| `step_cost` | 0.03 | Per-round penalty against stalling | Disabling it makes 10% of self-play games hit the 99-round cap |
| `urgency` | 3.0 | Multiplies `step_cost` by up to 4x late in the game | Setting it to 0 gains nothing |
| `zero_penalty` | 0.15 | Discounts the continuation value after burning qi to 0 | **Dropping to 0.05 makes `strong` fall from 100% win rate to 0%** |

`zero_penalty` repairs a model bias: the one-sided `mu` cannot express "the opponent
will target me", so `V(0,.)` is systematically overestimated (measured +0.69). It is
not a taste knob.

There is also a hard control, **loop detection** (`anti_loop`). When a cycle is
detected, moves already used in the same state are excluded and moves that change qi
are preferred. Measured trigger rate: 3.0%; after triggering, 93.5% of the time the
state actually advances.

## 4. Round annealing

`p = elapsed rounds / (expected length - 1)`, and
`step_cost(p) = step_cost * (1 + urgency * p)`. Stalling becomes more expensive late
in the game, forcing a move that breaks the deadlock. Setting `round_total = 1`
(saturation from the first move) drops the (1,1) win rate from 96% to 79% — annealing
is not decoration.

## 5. Opening

The first move is not decided by BR but sampled from an **opening book**. Reason: BR
is a deterministic argmax and, with no history, puts all probability on one move;
an opponent can discover it within a few games and beat it with a fixed script.

There is one book per style, with a "share of qi-burning openings capped at 20%"
(雷切 at 3 qi burns all qi at once, effectively handing over the tempo).
`opening="off"` lets BR pick the first move: win rate over 13 patterns at (3,3)
rises from 80% to 96%, but the first move becomes predictable, so it is only suitable
for exploitation-first scenarios.
