# Active Improvement Directions

This page tracks what is still worth working on. Its premise is the evidence in
[04 Results and falsifications](04-Results-and-Falsifications): weighting and routing
ideas have been exhausted, so the remaining leverage is on **corpus, priors, and
prediction granularity**, not on another mixing scheme.

## Priority 1 - Close the `two` gap at (3,3)

**Status:** open, product-level. The `two` pattern (防御 -> 馒头 -> switch to attack)
is beaten only 78% of the time at (3,3) under the default configuration.

- Localize with `python -m tools.trace --style two --start 3,3 --model default`
  (round-by-round channel weights, Q values, and regret).
- Do **not** remove `uniform` to "simplify": that drops the win rate to 25%.
- Candidate direction: improve the low-qi prior on "opponent will 吐气" rather than
  reweighting channels — see the structural fact in
  [02 Opponent model, section 5](02-Opponent-Model).

## Priority 2 - Rebalance the corpus toward low qi

**Status:** open, highest expected value. `(qa,qp) <= 2` is only about 1.3k steps of
the corpus, but every endgame benchmark and the entire (1,1) evaluation happen there.

- Generate more low-qi games with `tools/gen_corpus.py` and re-run
  `tools/train_context.py` / `tools/encoder.py`.
- Use paired evaluations (`--zoo 8`, same seed, same sampled styles) before claiming
  a gain; single reads differ by up to 0.3 across seeds.
- Watch for a regression on dispersed pressure and on the style zoo.

## Priority 3 - Make raw moves a first-class artifact format

**Status:** open, prerequisite for any neural-network channel. Serialization currently
accepts only 6 categories, so marginalizing a raw-move NN collapses low-qi
alternation regret from 0.098 to 0.503 because it cannot separate 馒头 from 双馒.

- Extend the artifact schema to carry raw-move logits/probabilities.
- Re-evaluate the raw-move NN, which was significantly more stable in the 0-qi corner
  (1560 paired games, 1411 vs 1377 wins, p=0.0001).
- Only then consider wiring it in as a fourth channel; do not expect a win from
  predictive metrics alone (logloss halved, regret merely tied in the last study).

## Priority 4 - Per-state priors (requires solver interface changes)

**Status:** exploratory. Since channels share a common bias, a global weight vector
cannot fix cells such as (1,1). A per-`(qa,qp)` prior could in principle, but it means
changing the solver interface rather than the mixture.

- Keep exact BR: any change must preserve the "no approximation error in the decision
  layer" property.
- Treat this as a research track, not a release candidate.

## Explicitly not on the list

- Disagreement pricing / kappa sweeps — no total effect; correlation with regret is
  negative for 6 of 7 opponents.
- Learned routing between channels — best router is worse than `type` alone.
- More shaping-knob sweeps — 3x3x3 sweep found nothing beating the default.
- `tail` / `floor` tuning — dead under the default gate.

See [04 Results and falsifications](04-Results-and-Falsifications) for the evidence.

## How to contribute

1. Work in the private development repository (`yong-qi-game`), on `dev`.
2. Reproduce baselines with `python -m tools.bench` and `python -m tools.stable`.
3. Report paired differences with the same seed and the same sampled styles.
4. Promote only stable, green changes into the public 5.x snapshot.
