# Do quick throws help the intended receiver?

[Project overview](README.md) · [Detailed report (PDF)](Model_Review.pdf) · [Notebook](WR_Quick_Throw_Separation.ipynb) · [Experiment log](ANALYSIS.md) · [Prior work](#prior-work)

**Problem and hypothesis.** Could throwing 1.8 seconds after the snap instead of 2.3 beat a closing defender? The quarterback may also throw early because the wide receiver (WR) is already open.

**Proposed solution.** Flag shrinking gaps for a coach to review. Simulate both timings for the same receiver, route and depth. The observed passes show more room but no reliable gain in catches or yards.

## What the data show

We linked [NFL Big Data Bowl 2027](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data) player, play and game records to 10 tracking frames per second. All football data come from the [eight competition files](WR_Quick_Throw_Separation.ipynb#Run-the-notebook). A target is a pass intended for the receiver. Cushion measures the primary defender's distance at the snap. Separation measures the nearest defender's distance at release. They can be different defenders.

### Did the receiver already have more room?

We [matched 380 rookie targets](ANALYSIS.md#how-often-did-receivers-have-more-room) by receiver, route, alignment and coverage. Of 166 quick passes, 106 (63.9%) beat the receiver’s usual separation on later throws. Weighted linear regression adjusting for cushion and game context estimated **+0.77 yards** (95% interval +0.31 to +1.23).

![Separation before and after adjusting for starting space](figures/matched-separation.png)

*2023–24. Quick means 1.1–2.0 seconds after the snap and later means 2.1–3.0. The extra space at the snap was 0.85 yards for intended targets and 0.39 yards across all 2,286 matched routes, including untargeted routes.*

### Did more room translate into catches and yards?

We [matched 767 slants, outs and hitches](ANALYSIS.md#quick-throws-across-three-seasons) by route, air yards (depth), season and career year. Comparing 1.6–2.0 seconds with exactly half a second later for the same receiver left 98 targets to 20 players.

| Same receiver | Early | Later | Early minus later | 95% interval |
|---|---:|---:|---:|---:|
| Separation at release | 4.42 yd | 2.90 yd | +1.52 yd | +0.56 to +2.47 |
| Catch rate | 80.40% | 77.41% | +2.99 percentage points | −6.69 to +12.47 |
| Receiving yards per target | 5.84 | 6.22 | −0.38 yd | −1.69 to +0.86 |

![Separation is greater on earlier throws. The catch and yardage intervals include zero.](figures/receiver-timing.png)

*2023–25. Each lower row adds one filter. The highlighted row includes 46 early and 52 later targets in 85 games. Coverage and cushion could differ. Intervals use 5,000 receiver resamples.*

The studies used different time windows and matching rules. We weighted by receiver before balancing matched groups. Both studies found more space. The catch and yardage intervals allow gains or losses. In [436 catches matched by route and depth](ANALYSIS.md#did-receivers-gain-more-yards-after-the-catch), removing one 80-yard gain cut the extra yards after the catch from 0.44 to 0.01.

## How the simulation works

Players can react once a pass is in flight. To estimate what waiting might have changed, we use **Monte Carlo simulation** to average possible movements from similar plays. We train each model on a measurable target and calculate the timing advantage from its forecasts.

| Model and purpose | Predictive variables | Training target |
|---|---|---|
| [128-tree conditional density forest](WR_Quick_Throw_Separation.ipynb#Simulate-the-half-second-before-release) for the wait | Time since snap, depth, sideline distance, positions, velocities, acceleration and closing speed | How far the defender’s position relative to the receiver departs from straight-line motion along and across the field in 0.5 seconds |
| [500-tree conditional density forest](WR_Quick_Throw_Separation.ipynb#How-the-two-choices-are-simulated) for flight | Route, pass depth, slot or outside alignment and relative position at release | Change in relative position from release to arrival, in yards along and across the field |
| [Regularized logistic regression](WR_Quick_Throw_Separation.ipynb#What-the-models-see) for catches | Release gap, receiver velocity, distance from intended depth and sideline, play context | Catch = 1. Incompletion or interception = 0. The model predicts a probability. |
| [Ridge regression](WR_Quick_Throw_Separation.ipynb#How-the-two-choices-are-simulated) for yards after catch (YAC) | Play context plus release and arrival gaps | Continuous yards after a completed catch. Predicted gains stop at the goal line |

Our [random forests for conditional density estimation (RFCDE)](https://arxiv.org/abs/1804.05753) sample paired movements to allow different turns from similar starts. Ridge limits overfitting with correlated inputs.

**Fixed context.** Route, air yards, alignment, career year, coverage, cushion, motion, down, yards to go and distance to the goal. Recorded coverage and depth are hindsight assumptions. The revised catch model uses release information and excludes arrival and early/late labels. The arrival gap feeds the YAC model.

**What counts as an advantage?** For each simulated path we calculate

> Expected receiving yards per target = catch probability × (air yards + expected YAC).

Average paths within plays and plays within receivers. Give receivers equal weight. Subtract the delayed forecast from the immediate one for each outcome. Misses earn zero yards. Untargeted routes inform movement only.

**Example.** A five-yard pass with a 70% catch chance and a three-yard run is worth 5.6 yards. With a 60% chance and five-yard run, waiting is worth 6.0. Here the earlier throw helps catches but costs 0.4 yards.

## Training and evaluation

- **Training data.** The movement pool included 1,772 routes. Of 252 tracked targets, 213 had recorded arrivals. Arrival was missing on 34 of 85 misses versus 5 of 167 catches. Using release features let us train the revised catch model from 1,968 targets to 75 receivers with known cushion. We tuned ridge by minimizing squared YAC error on catches.
- **Validation.** Two rounds of five-fold validation held out whole receivers and their plays. Three inner groups tuned model settings. We repeated checks excluding shared games and defenders, then predicted later seasons from earlier ones. All seasons have already been explored.
- **Testing.** Five of 130 tracked throws lacked cushion, including three later warnings. We scored 125 throws to 43 receivers, selected separately from the 98 matched targets. On real waits, we forecast from half a second before release and checked the actual outcomes.

## Model comparisons

### Can we forecast a shrinking gap?

A warning means the model expects the gap to shrink in the next half second. The receiver starts 2–5 yards from the tracked defender. A small loss of space can still leave room for a catch.

| [Movement test](WR_Quick_Throw_Separation.ipynb#Throwing-before-separation-shrinks) | Mean absolute gap error on 70 waits | What it assumes |
|---|---:|---|
| Unchanged gap | 1.059 yd | The distance stays fixed |
| Straight-line projection | 0.401 yd | Both players keep their current velocity |
| Tuned ridge regression | 0.395 yd | A weighted combination of movement features predicts the next gap |
| RFCDE | **0.313 yd** | Similar starts can produce several plausible movements |

The gap shrank after **45 of 48 warnings**. The forest caught 45 of 47 losses versus 44 for straight-line motion. Its gain over ridge was uncertain after adjustment (−0.002 to +0.176 yd). Across 267 waits with more routes and release times, the forest beat ridge by 0.055 yards (adjusted interval +0.005 to +0.113). This exploratory finding concerns movement only.

### Which catch model did we keep?

The **Brier score** averages squared differences between predicted catch probabilities and 0/1 outcomes. **Root mean squared error (RMSE)** measures receiving-yard error per target, penalizing large misses more heavily. Lower is better for both. The yardage test evaluates the whole model, including missed passes.

| [Test on the same 125 throws](WR_Quick_Throw_Separation.ipynb#How-well-did-each-forecast-predict-real-catches) | Brier score | Yards RMSE |
|---|---:|---:|
| Original logistic model using release and arrival gaps | 0.1933 | 4.63 |
| Play context only | 0.1843 | 4.59 |
| Context plus release gap | 0.1738 | 4.44 |
| **Revised logistic regression with receiver movement** | **0.1726** | **4.40** |
| Gradient-boosted trees for nonlinear interactions | 0.1710 | 4.39 |
| Blend of regression and boosted trees | 0.1695 | 4.37 |

**Selection rule.** We required at least 0.005 lower Brier error than the strongest simpler model, no worse log loss (a penalty for confident mistakes), and consistent gains across seasons and exclusion checks. We used 5,000 receiver resamples and 20,000 paired sign changes. None of nine primary comparisons passed Holm’s correction for multiple tests.

[Segmented logistic regression](WR_Quick_Throw_Separation.ipynb#Could-ordinary-regression-explain-the-apparent-ML-gain) allowed changes in slope at fixed distances and speeds. It scored 0.1696. The blend improved by 0.0001 (95% interval −0.0093 to +0.0096) and lost both season checks. We kept the revised logistic model chosen before testing to avoid selecting a model by the advantage it predicted.

### Did Combine tracking help?

On [86 warnings](ANALYSIS.md#can-combine-tracking-identify-who-benefits-most), we tested sensor inputs and interactions against official measurements and grades, including 100 shuffled profiles. Adding Gauntlet and dash speeds to boosted trees lowered Brier error from 0.16672 to 0.16635. The gain reversed in 2025. [Route drills](ANALYSIS.md#do-wr-route-drills-tell-us-who-benefits-from-throwing-early) scored 0.17155. NFL-only segmented regression did best at 0.16313. Adding sensors to a separate YAC tree model changed receiving-yard RMSE from 4.02 to 4.03 yards.

## Simulation checks

We simulated both timings on **41 quick throws to 26 receivers** with warnings. Two timings × two repetitions × 512 movement draws × four flight draws × 41 throws yielded **335,872 simulated outcomes**. Those draws reuse the same 41 observations.

| [Revised model](ANALYSIS.md#does-a-better-catch-model-change-the-result) | Throw now | Wait 0.5 s | Early minus later |
|---|---:|---:|---:|
| Catch probability | 75.84% | 64.91% | +10.93 percentage points |
| Expected yards per target | 5.724 | 4.978 | +0.747 yd |

*Differences use unrounded forecasts. In 200 refits the middle 97.5% of gains ranged from +6.99 to +16.50 points and +0.41 to +1.17 yards. All refits assume the same pass remains possible.*

![Prediction errors on real throws and modeled differences after filtering paths](figures/catch-replay.png)

*Left, catch prediction errors on 125 throws. Right, the same 32 plays before and after excluding delayed paths more than a yard past the target. The revised model’s advantage fell from 10.0 to 4.5 points and from 0.70 to 0.32 yards.*

| Additional test | What it tells us |
|---|---|
| [Original simulation](ANALYSIS.md#what-if-the-quarterback-waited-on-those-same-quick-throws) | On the same 41 throws, the older catch model gave +2.62 points and +0.19 yards. Removing both gaps from that version reduced both gains to zero. |
| [Remove timing or hold one player still](ANALYSIS.md#does-defender-movement-explain-the-difference) | In a separate 49-throw replay without release time, the early advantage nearly disappeared. A defender can run past a stationary receiver. |
| [Hide the defender](WR_Quick_Throw_Separation.ipynb#What-if-we-hide-the-defender) | The receiver-only warning agreed with the two-player warning on 62% of comparable waits. It cannot reliably replace missing defender tracking. |
| [Change flight assumptions](WR_Quick_Throw_Separation.ipynb#Throw-now-or-wait-on-a-warning) | On 36 recorded arrivals, freezing the gap gave 1.90 yards of error versus 1.56 for the forest. Adding relative velocity and a 0.3-second projection cut error to 0.55 with little change in catch accuracy. |
| [Change one input group](WR_Quick_Throw_Separation.ipynb#How-much-depends-on-keeping-the-target-depth-fixed) | Changing only the gap gave +6.46 percentage points for catches. Changing only receiver position and motion gave +3.90. Both players influence the gap. These estimates need not add up. |

## What is missing?

- **Comparable plays.** Four quick throws had a later example matching route, depth, career year and time shift. None also matched coverage and cushion within half a yard. Pressure could prevent the delayed throw.
- **Calibration.** Receivers caught 36 of 41 quick passes. With equal receiver weights, the observed 85.26% exceeded the forecast by 9.42 points. On 45 different later warnings, we predicted 54.21% versus 57.99% observed. The error on the unobserved alternative is unknown.
- **Defender identity.** The simulation follows one defender. On four quick throws the tracked and nearest gaps differed by over half a yard even at release.
- **Playing time.** Only 15 receivers had warnings at both timings. Seven to nine contributed when limiting exposure to the first 10, 20 or 40 targets. The 26 replay receivers fall below our 30-player minimum. Weighting cannot recover missing opportunities.

## Conclusion

Early throws found more space. The evidence cannot establish that throwing earlier caused more catches or yards. Use warnings for video review. Check who closed the gap and whether the throw remained possible. The results do not support a timing rule or a Combine-based receiver ranking.

## Next steps

1. **New games.** Freeze models and thresholds first. Check gap error, catch calibration and yardage error for new receivers. Track pressure and changes in coverage where available.
2. **Randomized practice.** Set minimum useful gains and sample size in advance. Randomly assign early or delayed release cues for the same quarterback, receiver, route, depth and coverage. Include every assigned repetition, even impossible throws. Compare catches and yards per assignment with uncertainty by receiver.

## Prior work

- Pospisil and Lee (2018) developed [RFCDE](https://arxiv.org/abs/1804.05753) to estimate distributions of possible outcomes.
- Yurko, Nguyen and Pelechrinis (2024) modeled alternative defender positions at the catch in [NFL Ghosts](https://arxiv.org/abs/2406.17220). See their [research code](https://github.com/ryurko/nfl-ghosts).
- Lucca Ferraz’s [Ghostbusters](https://www.kaggle.com/competitions/nfl-big-data-bowl-2026-analytics/writeups/ghostbusters-back-off-man-im-a-data-scientist) and [R implementation](https://github.com/lucca-ferraz/nflbigdatabowl2026/blob/main/code/catch_prob_over_cde.R) average catch probabilities over defender locations for a fixed throw. Our [historical comparison](WR_Quick_Throw_Separation.ipynb#What-the-defender-simulation-can-tell-us) follows that idea. Our Python timing model also simulates how both players move before release.
- Cawley and Talbot (2010) explain why selecting models on evaluation data can bias results in [On Over-fitting in Model Selection](https://jmlr.org/papers/v11/cawley10a.html).

## Code and data

[Notebook and setup](WR_Quick_Throw_Separation.ipynb#Run-the-notebook) · [Model tests](WR_Quick_Throw_Separation.ipynb#Retesting-the-catch-model-on-shrinking-windows) · [Full research history](ANALYSIS.md)

The [MIT license](LICENSE) covers the project’s original code and accompanying documentation. Competition data remain subject to the [Kaggle rules](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/rules). Obtain the files through [Kaggle](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data) and keep them out of the repository. Third-party works retain their own terms.
