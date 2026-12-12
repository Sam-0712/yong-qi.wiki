# Opponent Model

The opponent model consists of four **pluggable channels**, each producing a
distribution over the next move on the same legal-move set.

| Channel | What it is | Sample efficiency | Strengths |
|---|---|---|---|
| `type` | Bayesian posterior over 9 hand-written pattern scripts | High (a few moves identify the type) | Scripted routines (4-hand, 2-hand, converter, turtle) |
| `context` | Contextual n-gram counts with hierarchical back-off | Medium | Cycles, low-qi alternation, biased fixed patterns |
| `hand` | 14 hand-written factors (category frequencies, etc.) | High | Already falsified: worse logloss than uniform; off by default |
| `uniform` | Uniform distribution ("I know nothing") | - | Truly random opponents; safety net under uncertainty |

## 1. Mixture: exponential weighting by predictive likelihood

```
log w_c  <-  decay * log w_c  +  eta * log p_c(actual move)
p(m)     =  sum_c w_c * p_c(m) / sum_c w_c
```

With `eta=1, decay=1` this is Bayesian model averaging. The `uniform` channel has an
explicit prior (`null_weight = 0.4`), meaning "treat the opponent as unstructured
until it is shown to have structure".

This prior is a **binary switch, not a continuous knob**: moving 0.4 to 0.2 or 0.1
does not rescue `random` (0.71 / 0.72 versus 0.49 at 0.4); it only lands between two
bad options.

## 2. Why hard switching was replaced by a mixture

Earlier versions used hard switching (use `type` when its posterior is confident,
otherwise use `context`). Measured defects:

- **Worse than both channels**: for the OOD opponent `strong` at low qi, `type`
  scored 0.086 and `context` 0.252 regret/game, while hard switching scored
  **1.053**. The gate kept flipping as history accumulated, producing a policy equal
  to neither A nor B; path dependence then amplified an early wrong step.
- **The criterion did not measure confidence**: the old criterion
  `known_mass ~ 1 - w_random` was almost constant, and `top_known < 0.25` was always
  true under a uniform prior (1/9). In practice it meant "always use context at the
  start, always flip back to type after a few observations".
- **Exploitable**: the gate is a deterministic function of history, so an opponent
  can steer the AI onto its weaker channel after a few moves.

After switching to a weighted mixture, `strong` improved from 1.014 to 0.086 (12x)
and `random` from 0.928 to 0.44.

## 3. Key context-channel fix (5.1)

In the old feature spec, the `full` key was
`(opponent's last two categories, our last category, qa, qp)`. The "our" dimension was
the problem:

- in the corpus, "our" was a scripted bot;
- online, "our" is the BR agent.

Their move distributions differ completely, so **the entire key drifted online**.
Switching to the opponent's own history only (`hist=opp2`) produced the following on
the same data:

| Metric | Old spec | New spec |
|---|---|---|
| pressure logloss / acc | 1.201 / 0.403 | **0.372 / 0.904** |
| alternate_low logloss / acc | 0.474 / 0.837 | **0.242 / 0.993** |
| Overall logloss / acc | 0.995 / 0.587 | **0.698 / 0.774** |
| Artifact size | 214 KB | **97 KB** |

Two other changes were made but were not the main cause:

- **Count gating** (`p = (n*p_level + lambda*p_parent)/(n+lambda)`, lambda=16): on its
  own it is **net negative** — it also suppresses the thin-phase signal for
  alternate_low (regret 0.098 -> 0.199). It must ship together with the fix above.
- **Raw moves instead of 6 categories**: only moved pressure from 1.201 to 1.076, a
  secondary effect.

## 4. Where each channel applies (measured)

- `type` is strongest on **in-library** patterns (exploit4/two drop to 0) and weakest
  **out of distribution**.
- After the fix, `context` is strongest **out of distribution** (style zoo 0.605;
  four-channel mixture 0.675) and clearly better on defensive.
- `uniform` is irreplaceable only against truly random opponents (removing it moves
  random from 0.296 to 0.645).
- Removing `uniform` (the `lean()` preset) markedly improves the style zoo but drops
  `two` at (3,3) from 78% to 25% — a **trade**, not an improvement.

## 5. One important structural fact

At (1,1) there is a cell that loses 0.043 per step. Broken down by channel:

```
True Q: 吐气 0.857 > 防御 0.815 = 跳 0.815 > 馒头 0.774
Each channel's own Q(吐气)/Q(防御):
  type      0.012 / 0.367
  context   0.232 / 0.302
  uniform   0.077 / 0.341
```

**Every single channel believes Q(吐气) < Q(防御).** The mixture is a convex
combination of these Q values, so any weight vector (including oracle routing and
min-mixtures) preserves the wrong ordering. Fixing it requires changing the channels'
prior about "the opponent will 吐气 at low qi" — a corpus/model-side change, not a
weighting-side change.

The same shape recurs elsewhere: **failure is shared bias, not epistemic
uncertainty.**
