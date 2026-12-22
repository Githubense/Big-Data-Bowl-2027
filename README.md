# Do quick throws help the intended receiver?

[Detailed report](MODEL_REVIEW.md) · [Detailed report (PDF)](Model_Review.pdf) · [Notebook](WR_Quick_Throw_Separation.ipynb) · [Run the analysis](WR_Quick_Throw_Separation.ipynb#Run-the-notebook)

**Throw now or wait half a second?** A quarterback might throw early because the receiver is already open. Would releasing before the defender closes improve catches and yards?

## What happened on real passes?

In the [NFL Big Data Bowl 2027 data](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data), we matched 380 rookie targets by receiver, route, alignment and coverage. Weighted linear regression estimated **0.77 yards more separation** on quick throws after adjusting for starting space and game context.

![Extra space at the snap and at release](figures/matched-separation.png)

*2023–24. On 106 of 166 quick targets (63.9%), the receiver had more room than his average on similar later passes. We compared 1.1–2.0 versus 2.1–3.0 seconds after the snap. The +0.39 yards measures extra starting space across 2,286 routes.*

We then matched 767 passes by route, depth, season and career year at release times half a second apart. Requiring the same receiver left **98 targets to 20 players**. Early throws had 1.52 yards more space. Catch rates were 80.40% versus 77.41% and yards per target were 5.84 versus 6.22.

![The intervals for catch rate and yards include zero](figures/receiver-timing.png)

*2023–25. Each lower row adds one filter. The catch and yardage differences are uncertain. A target is a pass aimed at the receiver. Misses earn zero yards.*

## Proposed model

We only see one release. [Monte Carlo simulation](MODEL_REVIEW.md#how-the-simulation-works) compares both timings for the same receiver, route and depth. A warning means we expect the gap to shrink within half a second.

| Model | Predictors | Target |
|---|---|---|
| Random forest for conditional density estimation (RFCDE) | Player positions, velocities and acceleration | Relative movement over 0.5 seconds |
| Second RFCDE | Route, depth, alignment and spacing | Relative movement during ball flight |
| Logistic regression | Release gap, receiver position, velocity and play context | Catch probability from catches (1) and misses (0) |
| Ridge regression | Context and gaps at release and arrival | Yards after a catch |

For each timing, **expected yards per target = catch probability × (pass depth + expected yards after a catch)**.

## How we tested it

We tested on receivers excluded from training. The gap shrank after **45 of 48 warnings** on 70 real waits. On 125 throws, the revised model lowered catch probability error from 0.1933 to 0.1726 and yardage error from 4.63 to 4.40 yards. Blending boosted trees and regression barely beat segmented logistic regression (Brier score 0.1695 versus 0.1696). The gain missed the 0.005 threshold, so we kept logistic regression.

[Model comparisons](MODEL_REVIEW.md#model-comparisons) · [Simulation checks](MODEL_REVIEW.md#simulation-checks) · [Full experiment log](ANALYSIS.md)

<details>
<summary>Movement tests</summary>

We tested fixed gaps, straight-line motion, ridge regression, [receiver-only forecasts](WR_Quick_Throw_Separation.ipynb#What-if-we-hide-the-defender), [removing timing](ANALYSIS.md#does-defender-movement-explain-the-difference) and [alternative flight models](MODEL_REVIEW.md#simulation-checks).

</details>

<details>
<summary>Season checks and playing time</summary>

We weighted receivers equally and varied exposure at 10, 20 and 40 targets. [Combine speeds and drills](MODEL_REVIEW.md#did-combine-tracking-help) added no reliable value.

</details>

<details>
<summary>How we checked the simulations</summary>

The model underestimated catches on flagged quick throws by 9.42 percentage points. No later throw matched every condition.

</details>

## Conclusion and next steps

**Earlier throws found more space. We cannot establish that they caused more catches or yards.** On 41 flagged quick throws, 335,872 simulations favored throwing now by 10.93 percentage points and 0.75 yards per target.

Use warnings for video review. [Test on new games and randomize release cues in practice](MODEL_REVIEW.md#next-steps) before recommending a timing rule.

[Prior work on RFCDE, NFL Ghosts and Ghostbusters](MODEL_REVIEW.md#prior-work) · [MIT license for original code](LICENSE) · [Competition rules](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/rules)
