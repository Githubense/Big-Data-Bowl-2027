# Do quick throws help the intended receiver?

**When a defender is closing, should the quarterback throw now or wait half a second?** Early throws found receivers with more space. We found no reliable gain in catches or receiving yards. The quarterback may have thrown early because the receiver was already open.

[Printable report](Model_Review.pdf) · [Models and results](MODEL_REVIEW.md) · [Notebook](WR_Quick_Throw_Separation.ipynb) · [Research history](ANALYSIS.md)

## What happened on real passes?

Using NFL Big Data Bowl 2027 data, we matched 380 rookie targets by receiver, route, alignment and coverage. Quick throws had **0.77 yards more separation** after adjusting for starting space and game context.

![Extra space at the snap and at release](figures/matched-separation.png)

*2023–24. On 106 of 166 quick targets (63.9%), the receiver had more room than his average on similar later passes. We compared 1.1–2.0 versus 2.1–3.0 seconds after the snap. The +0.39 yards measures starting space across 2,286 routes.*

Next we matched 767 passes by route, depth, season and career year at release times half a second apart. Requiring the **same receiver** left 98 targets to 20 players. Early throws had **1.52 yards more space**. Catch rates were 80.40% versus 77.41% and yards per target were 5.84 versus 6.22. Both outcome differences were uncertain.

![The intervals for catches and yards cross zero](figures/receiver-timing.png)

*2023–25. Each lower row adds one filter to the first row. A target is a pass aimed at a receiver. Misses count as zero yards.*

## How do we test waiting?

Each play shows only one release. We simulate both timings for the same receiver, route and intended depth.

| Model | Purpose |
|---|---|
| Random forests for conditional density estimation (RFCDE) | Simulate possible gaps during the wait and ball flight from player positions and movement. |
| Logistic regression | Predict catch probability from separation, receiver position, velocity and play context at release. |
| Ridge regression | Estimate yards after a catch from context and simulated spacing while limiting overfitting. |

We compare catch probability and **expected yards per target** at both times. Expected yards equal catch probability × (pass depth + expected yards after a catch).

## Did it work?

We tested on receivers excluded from training. On 70 real waits, the gap shrank after **45 of 48 warnings**. On 125 throws, blending boosted trees with regression barely lowered catch prediction error versus flexible logistic regression (Brier score 0.1695 versus 0.1696). The gain missed our 0.005 threshold. We kept logistic regression.

On **41 quick throws** with a predicted loss of space, the simulation favored throwing now by **10.93 percentage points and 0.75 yards per target**. No later throw matched the route, depth, timing, career year, coverage and starting gap together. Use warnings for video review. A randomized practice test could establish whether acting on them helps.

<details>
<summary>Five-yard throws, playing time and yards after the catch</summary>

On a [five-yard out](ANALYSIS.md#who-closed-the-gap), the defender closed most of the gap. On a five-yard slant the receiver did. Removing one 80-yard gain from 436 matched catches cut the extra yards after the catch from 0.44 to 0.01.

</details>

<details>
<summary>Season checks and playing time</summary>

We weighted receivers equally in the replay and varied target counts. Combine speeds and route drills added no reliable predictive value. All three seasons have been explored.

</details>

<details>
<summary>How we checked the simulations</summary>

The 335,872 simulated outcomes reused 41 throws. The model underestimated the early catch rate by 9.42 points. On the same 32 throws, excluding paths more than a yard past the target reduced the estimated gain from 0.70 to 0.32 yards.

</details>
