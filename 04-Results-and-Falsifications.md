# Results and Falsifications

All numbers use `--start 1,1 --opening off`, 40 games per opponent, reported
separately for (1,1) and (3,3); the style zoo uses 8 sampled styles. Table entries are
**regret/game** — lower is better, and only comparable across models for the same
opponent.

## 1. Final default configuration

Default = `PlayerConfig()`: `gate="mix"` (type + context + uniform, no hand), all
shaping defaults, kappa=0, eta=1.

| Opponent | (1,1) | (3,3), production opening book |
|---|---|---|
| turtle | 0.086 | 0.101 |
| defensive | 0.660 | 0.633 |
| aggressive / anti_jump | 0.073 | 0.026 |
| cycler | 0.090 | 0.000 |
| mirror | 0.022 | 0.229 |
| two | 0.098 | **0.420** (win rate 78%) |
| exploit4 | 0.050 | 0.005 |
| converter (in-set) | 0.050 | 0.019 |
| dispersed pressure | 0.050 | 0.000 |
| low-qi alternation | 0.098 | 0.134 |
| random | 0.633 | 0.296 |
| strong (converter, OOD) | 0.086 | 0.052 |
| **Style zoo (OOD)** | **0.697** | **0.537** |

Win rates (with opening book): (1,1) 95.4%, (3,3) 85.1%; style zoo 77-78%.

## 2. Three approaches adopted

### 2.1 Context-channel feature fix (largest gain)

`hist=opp2` (opponent's own history only) + raw moves + drop qa + count gating
lambda=16.

- pressure logloss 1.201 -> **0.372**, acc 0.403 -> **0.904**
- low-qi alternation 0.474 -> **0.242**, acc 0.837 -> **0.993**
- context-only: defensive regret 0.834 -> **0.490** (8/8 seeds)
- artifact size 214 KB -> **97 KB**

Honestly: the channel-level result is solid, **but once it flows into the mixture
the gain is only 0.01-0.05 and is not significant across seeds**.

### 2.2 Mixture instead of hard switching

`strong` (OOD) 1.014 -> **0.086**, `random` 0.928 -> 0.44, total over the pattern
library -28%.

### 2.3 Style sampling in the corpus

With 20% style steps, style zoo 0.609 -> **0.551** (8/8 seeds), at a cost of +0.024
regret/game on dispersed pressure.

## 3. Four falsified approaches (with evidence, so they are not repeated)

### 3.1 Disagreement pricing (kappa)

```
Q(a) = (1-kappa) * sum_c w_c * Q_c(a) + kappa * min_c Q_c(a)
```

Sweeping kappa from 0 to 0.4 moved the total from 2.265 to 2.270 (unchanged), only
shifting gains from `random` to `defensive`. The decisive evidence is the
**correlation coefficient**: disagreement with the current step's regret was
**negative for 6 of 7 opponents**.

```
strong -0.37   random -0.01   defensive -0.17
exploit4 -0.29  converter -0.67  low-qi alternation -0.99
```

So "more disagreement -> more loss" does not hold. The reason is that **channels are
wrong together** (same corpus, same scripts), while disagreement is largest exactly
on cells where several moves are nearly equally good.

### 3.2 Decision-quality routing

Label offline with the oracle which channel should be trusted on each cell, then
train a small classifier to route at runtime.

- Upper bound on the pattern set was only 0.108/game (80% of labels were `type`);
- the best router scored 0.631 on the zoo, **still worse than type alone at 0.620**;
- it significantly hurt `random` (+0.304 +/- 0.112).

### 3.3 Neural network predicting "opponent's next move"

MLP (39 -> 64 -> 9, 3145 parameters):

| Metric | Count model | MLP |
|---|---|---|
| Overall logloss | 0.993 | **0.532** |
| Overall acc | 0.587 | **0.794** |
| **Regret/game (5 patterns + zoo)** | 0.556 | **0.526** |

Predictive metrics halved, regret merely tied. Two structural reasons:

1. **Serialization is not invertible**: the artifact format only accepts 6
   categories; fitting the NN in requires marginalizing by category, which collapses
   low-qi alternation regret from 0.098 to 0.503 (it can no longer distinguish
   馒头 from 双馒).
2. **No data in sparse regions**: `(qa,qp) <= 2` is only about 1.3k corpus steps, yet
   `--start 1,1` spends the whole game there.

The only positive result: a raw-move NN is significantly more stable in the **0-qi
corner** (1560 paired games, 1411 vs 1377 wins, p=0.0001), but it needs artifact
format support for raw moves before it can be deployed.

### 3.4 Relaxing shaping

A 3x3x3 sweep plus 100-game confirmation found no setting that beat the default on
regret/game.

- `zero_penalty` 0.15 -> 0.05: `strong` fell from 100% win rate to 0% (regret
  0.086 -> 2.75)
- All shaping off: 10 of 100 self-play games hit the 99-round cap (default: 0)

**And one earlier misreading was corrected**: the 0.043 per-step loss at (1,1) is
**not caused by shaping**. With step_cost/urgency disabled the agent's distribution
is identical; it comes from the channel models' relative valuation of "keeping qi"
(model gives 吐气 0.014, truth is 0.857).

## 4. One metric warning to remember

`regret/game` is strongly coupled to game length. Every knob that makes
`regret/game` look better (raising `step_cost`, lowering `round_total`) does so by
**taking fewer steps**; per-decision regret actually gets worse. When comparing
configurations, look at `regret/decision` as well.
