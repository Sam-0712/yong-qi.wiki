# Evaluation Methods

## 1. Why win rate is not an acceptance metric

With 80 games the standard error is about 4.5 percentage points, so "80% vs 77% did
not drop" is entirely within noise. More fundamentally, win rate mixes three things:
whether the opponent model is accurate, whether the opening book is good, and whether
the deadlock-breaking mechanism works.

Even with 3000 games a second problem remains: **BR only cares about the argmax
structure of Q**. A model with 80% hit rate can still rank Q backwards on the single
decisive cell. Therefore the primary metric is **per-decision regret**, and win rate
is only a secondary metric.

## 2. Ground-truth oracle: augmented MDP

Opponent strategies often depend on **phase**:

| Opponent | Dependency |
|---|---|
| low-qi alternation | Opponent's own previous move |
| mirror / anti_jump | Our previous move |
| 4-hand / 2-hand scripts | Round number |

Taking BR on the 36 states is equivalent to assuming the opponent redraws
independently each round, which systematically underestimates attainable value. The
fix is to append the phase the opponent actually reads to the state, producing an
augmented MDP of size `36 x 10^k` (at most 360 states), then run exact value
iteration. This yields the **attainable value upper bound** `V*` for that opponent.

Opponents with `needs=()` (converter, dispersed pressure, turtle, ...) collapse back
to 36 states; for them the augmented oracle and `best_response` must agree bit for
bit. A test guards this — it is the foundation of the whole evaluation setup.

## 3. Per-decision regret

```
regret = max_a Q_true(s,a) - sum_a pi_agent(a) * Q_true(s,a)
```

We use the **distribution** actually emitted by the agent to compute the expectation,
removing sampling noise. Opening decisions (drawn from the opening book rather than
BR) are reported separately: that is a deliberate safety cost, not a model error,
and mixing the two would unfairly blame the model.

### Two measurement traps you must know

1. **Shaping costs are included.** `step_cost` / `urgency` / `zero_penalty` make the
   agent's objective differ from true value. Therefore the **absolute value of
   regret is not "model error"**; it is only comparable across models for the same
   opponent.
2. **The sum of per-decision regret is not `V* - actual return`.** Every decision is
   benchmarked against "optimal from the current state", so after one wrong step the
   following states are charged again (double counting). It can exceed `V*` (e.g.
   `uniform` on the style zoo scores 1.524 > `V*` 0.742). Rankings are comparable, but
   the number cannot be read as "how much win rate was lost".

## 4. Two kinds of opponent: pattern vs style

This was the most important conceptual correction in the project.

| | **Pattern** | **Style** |
|---|---|---|
| Meaning | A specific idea / local set position | Overall attack/defense preference ratio |
| Dependency | Phase (round number, both previous moves) | Current state only |
| Representation | Discrete scripts, 5 with `needs` | 5-dimensional weights (samplable, estimable) |
| Learning | Model selection / sequence prediction, low sample efficiency | Parameter estimation, high sample efficiency |
| Human analogue | A memorized routine | **Closer to a human**: tendencies, no script |

The evaluation needs both:

- **Pattern library** (13 patterns): tests "can we beat known routines". Limitation:
  9 of them are already inside the type posterior's script library, so this is an
  **in-class** test.
- **Style zoo** (`--zoo N`): styles sampled from a Dirichlet and then sharpened,
  almost never exactly equal to a hand-written script. This is the **out-of-
  distribution** test and the only metric that can answer "how hard are unseen
  people to beat".

## 5. Sampling noise

The **absolute value** of style-zoo regret can differ by 0.3 across seeds (same
config: seed1 0.675 / seed2 0.406). Therefore:

- any conclusion about the zoo smaller than 0.1 must use a **paired difference**
  (same seed, same batch of sampled styles, only the tested config changes);
- a single reading is never enough;
- 8 styles are too few; use >= 8 and report mean +/- SE over 3-4 seeds.

## 6. Tools

```bash
# Main evaluation: regret + Wilson intervals; --zoo adds OOD styles
python -m tools.bench --models default,lean --games 40 --start 1,1 --opening off --zoo 8

# Round-by-round expansion: channel weights, each channel's prediction, mixture, Q,
# actual choice, and this step's regret
python -m tools.trace --style defensive --model default --start 1,1

# Stability gate (timeouts / latency / determinism / coverage / convergence);
# exits 1 on FAIL
python -m tools.stable
```
