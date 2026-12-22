# Do quick throws help the intended receiver?

[Detailed report](MODEL_REVIEW.md) · [Detailed report (PDF)](Model_Review.pdf) · [Notebook](WR_Quick_Throw_Separation.ipynb) · [Run the analysis](WR_Quick_Throw_Separation.ipynb#Run-the-notebook)

**Early throws found more space. We cannot establish that throwing sooner caused more catches or yards.** A defender might close the gap in half a second. The quarterback might also throw early because the receiver is already open.

## What happened on real passes?

We used [NFL Big Data Bowl 2027](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data) regular-season tracking. On 380 rookie targets matched by receiver, route, alignment and coverage, weighted linear regression estimated **0.77 yards more separation** at release after adjusting for starting space and game context (95% interval +0.31 to +1.23).

![Extra space at the snap and at release](figures/matched-separation.png)

*2023–24, 1.1–2.0 vs 2.1–3.0 seconds. On 106/166 quick targets (63.9%), the receiver had more room than his average on comparable later throws. The extra space at the snap averaged 0.85 yd (14.9%) on targets and 0.39 yd (6.5%) across 2,286 routes.*

The [8.01-point completion gap for passes to any teammate](MODEL_REVIEW.md#why-the-percentages-differ-across-studies) nearly vanished after balancing pass depth on comparable throws. To isolate the intended receiver, we [matched 767 passes](MODEL_REVIEW.md#which-passes-are-comparable) by route, air yards, season and career year at release times exactly half a second apart. Requiring the same wide receiver (WR) left **98 targets to 20 WRs**.

| Balanced result | Early | Later | Difference (95% interval) |
|---|---:|---:|---:|
| Separation at release | 4.42 yd | 2.90 yd | +1.52 (+0.56 to +2.47) |
| Catch rate | 80.40% | 77.41% | +2.99 points (−6.69 to +12.47) |
| Receiving yards per target | 5.84 | 6.22 | −0.38 (−1.69 to +0.86) |

![Only the separation interval excludes zero for the same receiver](figures/receiver-timing.png)

*2023–25, 46 early and 52 later targets in the same-WR comparison. Each lower row applies a different filter. Coverage and cushion could differ. A target is a pass aimed at the WR. Misses earn zero yards.*

On **36/46 early throws (78.3%)**, the WR had more space than his average on matched later throws. The balanced gap was 52.4% larger.

### When the model predicted less space in half a second

On [86 flagged targets in a separate sample](MODEL_REVIEW.md#when-the-model-predicts-a-shrinking-window), receivers caught **36/41 early passes (87.80%) vs 28/45 later (62.22%)**, a 25.58 percentage-point gap. Early passes were shorter (5.29 vs 8.76 air yards) and gained less per catch (6.39 vs 9.64 yd). That left **5.61 vs 6.00 yards per target**. Giving each WR equal weight reversed the yardage difference from −0.39 to +0.25. No pair matched the WR, route, depth, coverage and cushion.

## What the model produces

The 45 later throws happened on other plays. Our [ML simulation](MODEL_REVIEW.md#how-the-ml-system-tests-timing) replays each of the 41 early throws from the same frame, holding the WR, route, depth, cushion and coverage fixed. It estimates **throw now minus wait 0.5 seconds** in separation, catch probability and receiving yards per target.

| Model | Predictors | Target and purpose |
|---|---|---|
| Random forest for conditional density estimation (RFCDE) | Recent positions, velocity, acceleration and depth | Sample how the WR and defender move while waiting |
| Second RFCDE | Route, depth, alignment and relative position | Estimate how spacing changes during flight |
| Regularized logistic regression | Release gap, WR position and speed, play context | Predict a catch (1 vs 0) without needing arrival data |
| Ridge regression | Context and gaps at release and arrival | Predict yards after catch (YAC) while limiting overfitting |

[Monte Carlo simulation](MODEL_REVIEW.md#how-the-simulation-works) averages **catch probability × (air yards + expected YAC)** across paths. [Follow one real four-yard out](MODEL_REVIEW.md#one-real-play) through both forecasts.

## How well did it work?

- **Movement.** On 70 real waits, the gap shrank after 45/48 warnings (93.75%). Gap error was 0.313 yd vs 0.395 for ridge. The adjusted comparison was uncertain. Across 267 waits the forest improved by 0.055 yd.
- **Catches.** On [125 held-out throws to 43 WRs](MODEL_REVIEW.md#how-often-was-the-catch-forecast-right), revised logistic regression scored **0.714 ROC AUC and 78.00% accuracy** at 50%, vs 73.10% always predicting a catch, weighting WRs equally. Brier error fell from 0.1933 to 0.1726, log loss from 0.5759 to 0.5236 and yardage RMSE from 4.63 to 4.40 yd.
- **Model choice.** Blending boosted trees with regression barely beat segmented logistic regression (Brier 0.1695 vs 0.1696). The gain missed the 0.005 minimum and reversed in both season tests. We kept the prespecified logistic model. A [separate 1.5-second forecast](MODEL_REVIEW.md#why-the-percentages-differ-across-studies) scored 0.719 AUC and 66.60% accuracy on 1,072 targets. It predicts a catch only.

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

On [41 early throws with predicted shrinking gaps](MODEL_REVIEW.md#simulation-checks), 335,872 draws favored releasing early by **10.93 percentage points and 0.75 yards per target**. Excluding paths where the receiver ran past the intended depth by over a yard cut the estimate on the same 32 plays from 0.70 to 0.32 yards. Only one release happened. The replay assumes the same pass stayed available, so it cannot prove timing alone caused a gain.

[Scientific, NFL and Samsung criteria](MODEL_REVIEW.md#scientific-and-competition-criteria) remain open. We tested Combine sensors against regular-season performance. The sensors added no reliable value. Advanced catch models failed to beat the strongest simple alternative by our required margin. The public Kaggle notebook is pending. [Next steps](MODEL_REVIEW.md#next-steps) are to validate forecasts on new games and randomize timing cues in practice to test causality.

[Experiment log](ANALYSIS.md) · [RFCDE, NFL Ghosts and Ghostbusters](MODEL_REVIEW.md#prior-work) · [MIT license for original code](LICENSE) · [Competition rules](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/rules)
