# Stability and Gaps

## 1. Definition of stability

"Stable" does not mean "stronger"; it means **nothing goes wrong in the vast
majority of cases**. It is quantified by 17 checks, judged automatically by
`python -m tools.stable` (exit code 1 on FAIL).

13 patterns x starts (0,0)/(1,1)/(3,3)/(5,5) x 12 games = 624 games:

| Dimension | Observed | Threshold |
|---|---|---|
| Timeouts (99-round cap) | 0 / 624 | = 0 |
| Average / max rounds | 4.1 / 23 | Reference |
| Decision latency `act()` | p50 4.4 / p95 5.2 / **p99 5.5 ms** / max 8.2 | p99 < 30 ms |
| Total time per game | p50 14 / max 112 ms | Reference |
| Same-seed reproducibility | 18 games identical game by game | mismatches = 0 |
| Different seed | 17/18 games changed | >= 1 |
| 36-state full enumeration | 132 calls, 0 exceptions | = 0 |
| Bad distributions (illegal / unnormalized / NaN) | 0 / 2529 decisions | = 0 |
| Degeneration (single move >95%, streak >6) | 0 / 292 games | = 0 |
| Value iteration capped | 0 / 2373 (sweeps p99 = 54, cap 600) | = 0 |
| Anti-loop trigger rate | 3.0% | Reference (>50% means BR itself is looping) |
| Actual advance after anti-loop | 93.5% | >= 80% |

## 2. Three presets

| Preset | Purpose | Key difference |
|---|---|---|
| `stable()` | Default, nothing goes wrong | Bit-identical to `PlayerConfig()`; pins 15 fields that break stability if changed |
| `lean()` | Known structured opponent | Drops the `uniform` channel; better on style zoo, clearly worse on two/random |
| `sharp()` | Exploitation first | Relaxes shaping + BR picks the first move + more iteration headroom |

`sharp()` is FAIL in the acceptance table, but that is a **measurement convention**,
not weakness: `opening="off"` moves the first move from "the opening book (not
counted in regret)" into the regret ledger, structurally inflating `regret/game`.
Compared like-for-like on `regret/decision` it is actually lower, and (3,3) win rate
is +7 percentage points.

## 3. Known risks

### 3.1 Single-channel deadlock — only on channels with factor/category granularity

- Trusting only the built-in **GRU encoder** (factors -> categories): (0,0) once hit
  the 99-round cap in 30/130 games. After 5.1 removed the `robust` ghost term the
  measured rate is 0/130, but this path has **not been A/B validated**.
- Trusting only **hand-written 14 factors**: (5,5) once hit the cap in 7/10 games.
- A **raw-move** single-channel NN: 0/130 at (0,0), so it does not enter dead corners
  (though the longest game was 59 rounds — slow but not stuck).

The root cause is granularity: collapsing 馒头 and 双馒 into one category makes the
opponent at 0 qi look like "吐气 49-91%"; BR then misjudges 馒头 at (1,1) as winning
and both sides mirror into a 2-cycle fixed point. **anti_loop cannot rescue this**
(those games triggered it 15-24% of the time and fell back into the same cycle).

Conclusion: when choosing a default channel, look at **prediction granularity**, not
just the number of channels.

### 3.2 `two` wins only 78% at (3,3)

This is the only product-level gap so far, and the easiest script for a human to
reproduce (防御 -> 馒头 -> switch to attack). Removing the `uniform` channel drops it
to 25%, so the default must keep `uniform`.

### 3.3 Insufficient low-qi corpus

`(qa,qp) <= 2` is only about 1.3k corpus steps (70% of games start at (3,3)), while
endgame evaluation lives entirely in that region. This is the decisive reason
"why the neural network did not win".

### 3.4 Two dead knobs

`tail` / `floor` (encoder calibration parameters) do not participate in decisions at
all under the default configuration (`gate="mix"` + `mix_hand=False`) — the encoder
only supplies `steps` for annealing. Do not treat them as tuning levers.

## 4. Next steps

See [06 Active improvement directions](06-Active-Improvement-Directions).
