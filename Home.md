# Courage (勇气) - Algorithm Wiki

Courage (勇气) is a small, simultaneous-move, perfect-information strategy game. Its
state space has only 36 cells, so **search is not the bottleneck — opponent modelling
is**. This wiki records the algorithm, the evaluation methodology, and the measured
results.

The code repository contains only the stable public snapshot (`main`); algorithm
notes and development history stay here so that the code does not churn with every
documentation edit. Development and testing happen in the private `yong-qi-game`
repository.

## Navigation

| Page | Contents |
|---|---|
| [01 Algorithm overview](01-Algorithm-Overview) | Decision chain, why 36 states are complete, exact best response |
| [02 Opponent model](02-Opponent-Model) | Four channels, mixture, calibration, and where each channel applies |
| [03 Evaluation methods](03-Evaluation-Methods) | Augmented-MDP oracle, per-decision regret, style zoo, measurement pitfalls |
| [04 Results and falsifications](04-Results-and-Falsifications) | Final numbers plus every rejected approach, with evidence |
| [05 Stability and gaps](05-Stability-and-Gaps) | Stability gate, acceptance lines, known gaps |
| [06 Active improvement directions](06-Active-Improvement-Directions) | Open problems and what is worth trying next |

## Current status (5.0)

- Decision core: exact best response (BR) over 36 states, no approximation.
- Opponent model: `type` (a posterior over 9 hand-written patterns) + `context`
  (contextual n-gram) + `uniform` (unstructured), mixed by exponential weighting of
  predictive likelihood.
- Stability gate: 13 patterns x 4 starts x 12 games = 624 games, 0 timeouts,
  decision p99 5.5 ms, identical game-by-game results for the same seed.
- Win rates: start (1,1) 95.4%, (3,3) 85.1%; out-of-distribution "style zoo" 77-78%.

## Three conclusions to remember

1. **The quality ceiling comes from small samples plus randomness, not from the
   algorithm.** A game has only 7-9 decision points, and the (1,1) region accounts
   for roughly 1.3k steps in the corpus.
2. **Predictive metrics (logloss / accuracy) are not acceptance metrics.** We measured
   a case where logloss improved from 0.474 to 0.435 while decision regret worsened
   from 0.098 to 0.190.
3. **Failures are usually "all channels wrong together", not "channels disagreeing".**
   Disagreement-pricing and channel-routing schemes therefore do not help: they only
   act between channels, not on a shared bias.
