# Do quick throws help the intended receiver?

[Project overview](README.md) · [Detailed report (PDF)](Model_Review.pdf) · [Notebook](WR_Quick_Throw_Separation.ipynb) · [Experiment log](ANALYSIS.md) · [Prior work](#prior-work)

[Observed sample](#which-passes-are-comparable) · [86 flagged throws](#when-the-model-predicts-a-shrinking-window) · [ML implementation](#how-the-ml-system-tests-timing) · [Predictors and targets](#how-the-simulation-works) · [Accuracy and AUC](#how-often-was-the-catch-forecast-right) · [One real play](#one-real-play) · [Criteria](#scientific-and-competition-criteria)

**Problem and hypothesis.** Does throwing half a second earlier give the same wide receiver (WR) more separation, catches or receiving yards per target? A defender may close during that wait. An existing opening may also explain the early release.

**Proposed implementation.** Replay each flagged early throw twice from the same tracking frame. Estimate early minus later for each outcome. Real passes show more space. The simulation favors early throws when space is shrinking, but the observed data do not establish a catch or yardage gain.

## What the data show

We linked [NFL Big Data Bowl 2027](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data) player, play and game records to 10 tracking frames per second. All football data come from the [eight competition files](WR_Quick_Throw_Separation.ipynb#Run-the-notebook). A target is a pass intended for the receiver. Cushion measures the primary defender's distance at the snap. Separation measures the nearest defender's distance at release. They can be different defenders.

### Did the receiver already have more room?

We [matched 380 rookie targets to 37 WRs](ANALYSIS.md#how-often-did-receivers-have-more-room) by receiver, route, alignment and coverage. Of 166 quick passes, 106 (63.9%) beat the receiver’s usual separation on later throws. Weighted linear regression adjusting for cushion and game context estimated **+0.77 yards** (95% interval +0.31 to +1.23).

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

*2023–25. Each lower row applies a different filter. The highlighted row includes 46 early and 52 later targets in 85 games. Coverage and cushion could differ. Intervals use 5,000 receiver resamples.*

The studies used different time windows and matching rules. We weighted by receiver before balancing matched groups. Both studies found more space. The catch and yardage intervals allow gains or losses. In [436 catches matched by route and depth](ANALYSIS.md#did-receivers-gain-more-yards-after-the-catch), removing one 80-yard gain cut the extra yards after the catch from 0.44 to 0.01.

## Which passes are comparable?

A quick pass can exploit an existing opening. On 96/166 quick targets (57.8%) the WR started with extra space. Of those 96, 75 (78.1%) also had more space at release. Without that head start the count was 31/70 (44.3%). The average extra cushion was 0.85 yards (14.9%) on targets and 0.39 yards (6.5%) across all matched routes. Receiving yards include air yards and yards after catch (YAC) on completions. Incompletions and interceptions earn this receiver zero.

| Match | Early catches | Later catches | Balanced catch rates | Balanced yards per target |
|---|---:|---:|---:|---:|
| Route, air yards, paired clocks, season and career year | 326/429 (75.99%) | 257/338 (76.04%) | 75.84% vs 75.11% | 5.62 vs 6.05 |
| Also same WR | 36/46 (78.26%) | 38/52 (73.08%) | 80.40% vs 77.41% | 5.84 vs 6.22 |

*Raw counts give each pass a vote. Balanced rates start with inverse receiver volume, then balance the two timings within each matched group. A receiver who gets many targets otherwise has more influence. These weights change which opportunities matter most.*

The 767 passes involve 66 WRs in 421 games. Early throws had 4.05 versus 3.10 yards of space. Their catch difference was +0.73 percentage points (95% interval −8.03 to +10.00) and the yardage difference was −0.43 (−1.36 to +0.53). Requiring the same WR retains just 98/767 targets (12.8%). In that group the raw yardage difference is +0.29, but balancing gives −0.38. The direction depends on weighting.

**How often was there more room?** On 36 of 46 early targets (78.3%), separation exceeded that WR’s average on matched later throws. Of those 36 throws, 28 were caught. The 36 catches in the table include eight other early throws. The balanced release gap was **52.4% larger** than the later average (4.42 vs 2.90 yards).

**Where did the yards go?** Per target, the early group gained 0.276 more yards through the air on completions but 0.655 fewer after the catch. Together that gives −0.379 yards (−6.1%). Both components count misses as zero. Neither difference is statistically clear.

As a separate check, matching coverage and alignment instead of WR left 362 targets to 58 players. Separation still favored early throws by 0.95 yards. The catch difference was −4.01 points (−18.69 to +11.25). In the original 380-target study, requiring five targets at each timing left 11 of 37 WRs and a +0.56-yard adjusted gap. Requiring ten left four. The 767-target study includes 31/32 prospects drafted in rounds 1–3, 27/45 in rounds 4–7 and 8/30 undrafted. Weighting cannot recover missing opportunities.

### Why the percentages differ across studies

- **Any teammate.** On [5,351 passes](ANALYSIS.md#do-earlier-throws-cause-more-completions), adjusted completions were 72.7% vs 64.7% (+8.01 points before rounding). Early passes averaged 3.7 air yards vs 6.8. On the 5,045 passes with overlapping distances, matching the distance mix reduced the gap from +5.27 to +0.02 points (69.47% vs 69.45%). Depth can itself change with timing.
- **Whole play.** Separate forests on [14,691 decisions](WR_Quick_Throw_Separation.ipynb#Testing-the-release-decision) allowed other targets, sacks and scrambles. The simulation gave +9.92 completions per 100 but −0.67 net yards per decision. Two synthetic million-play checks reproduced about eight extra completions per 100 both with a timing effect and with selection alone. They illustrate ambiguity and add no NFL observations.
- **One catch at a fixed clock.** The [1.5-second forecast](WR_Quick_Throw_Separation.ipynb#Predicting-a-catch-before-release) used 1,072 rookie WR targets and NFL context and motion. It excluded release time and final pass depth. Boosted trees scored 0.7193 ROC AUC and 0.20290 Brier vs 0.6945 and 0.21027 for logistic regression, a 3.51% Brier reduction per target. At a 50% cutoff the trees had 66.60% accuracy vs 67.16% for regression and 61.57% always predicting a catch (660/1,072). The Brier gain passed the fixed-forecast comparison (Holm p = 0.0167), but only 88/200 training refits cleared 0.005. The 95% refit range spanned −0.0032 to +0.0134. This test predicts one outcome and contributes no numbers to the two-timing replay.

## When the model predicts a shrinking window

**Did the quick throw beat the defender?** Six tracking frames helped predict whether separation would shrink over the next half second. Of 125 test throws, 86 drew a warning. This comparison covers 35 WRs in 68 games. It uses different filters from the 98-target comparison.

![Early throws had a higher catch rate, shorter air distance and fewer receiving yards per catch and per target](figures/shrinking-throw-outcomes.png)

*Observed results, one vote per target. The first panel shows catches out of attempts. The next three show yards. Air yards measure pass depth, including on misses. Receiving yards per target count misses as zero.*

**Why the catch rate and yardage disagree.** Receivers caught 36/41 early passes (87.80%) vs 28/45 later (62.22%), a 25.58 percentage-point gap. But the early passes traveled 5.29 air yards on average versus 8.76. Each early catch gained 6.39 yards versus 9.64 later. The 36 early catches earned 230 yards on 41 targets (5.61 per target). The 28 later catches earned 270 yards on 45 targets (6.00 per target).

**Playing time changes the comparison.** Giving each WR equal weight within each group changes the catch rates to 85.26% vs 57.99% and the yards per target to 5.71 vs 5.46. The yardage difference flips from −0.39 to +0.25. Only 15 WRs had both timings. Just three pairs matched the same WR, route and air yards. None also matched coverage and starting cushion within half a yard.

### How the ML system tests timing

The 45 later throws happened on other plays. For each of the 41 early throws, what if the quarterback held the ball for 0.5 seconds? We cannot just follow the players after release. They can already react to the pass.

The [notebook](WR_Quick_Throw_Separation.ipynb#Paired-forecasts-on-the-41-early-throws) starts both forecasts at the same frame. It holds the WR, route, air yards, cushion and coverage fixed. A movement forest simulates the wait. A second forest simulates flight. Logistic regression predicts a catch at each release, and ridge regression predicts yards after a catch. Monte Carlo averaging gives two estimates per target. We subtract the delayed estimate from the immediate one, then average within WR and across WRs.

| Same 41 early targets | Release now | Wait 0.5 s | Now minus wait |
|---|---:|---:|---:|
| Gap to the tracked defender | 3.84 yd measured | 2.79 yd forecast | +1.05 yd |
| Predicted catch probability | 75.84% | 64.91% | +10.93 points |
| Expected receiving yards per target | 5.724 | 4.978 | +0.747 yd |

*These are paired forecasts for 26 receivers. Differences use unrounded values. The warnings select plays with a predicted loss of space, so the gap difference is expected by design.*

**What can we attribute to timing?** Throwing sooner may use an opening before it disappears. It cannot create space that already existed. The replay assumes the same pass stays available. Pressure, a coverage switch or a WR running past the catch point could make the delayed pass impossible. The 25.58-point observed gap and the 10.93-point forecast compare different situations. Neither tells us how much of the observed gap timing alone caused.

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

**Reading the output.** A five-yard pass with a 70% catch chance and a three-yard run is worth 5.6 yards. With a 60% chance and a five-yard run, waiting is worth 6.0. A higher completion rate can still cost yards.

## Training and evaluation

- **Training data.** The movement pool included 1,772 routes. Of 252 tracked targets, 213 had recorded arrivals. Arrival was missing on 34 of 85 misses versus 5 of 167 catches. Using release features let us train the revised catch model from 1,968 targets to 75 receivers with known cushion. We tuned ridge by minimizing squared YAC error on catches.
- **Validation.** Two rounds of five-fold validation held out whole receivers and their plays. Three inner groups tuned model settings. We repeated checks excluding shared games and defenders, then predicted later seasons from earlier ones. All seasons have already been explored.
- **Testing.** Five of 130 tracked throws lacked cushion, including three later warnings. We scored 125 throws to 43 receivers, selected separately from the 98 matched targets. On real waits, we forecast from half a second before release and checked the actual outcomes.

### What enters each model and when?

The [notebook](WR_Quick_Throw_Separation.ipynb#Data-and-definitions) joins play participation to the schedule by game ID, prospects and Combine by player ID and draft year, and participation to tracking by game, play and player. It aligns on snap, forward pass and arrival timestamps. Each frame is 0.1 seconds. Only selected prospects are tracked. We follow the closest visible defensive back within five yards at the decision. The primary defender at the snap and the nearest defender in the supplied release statistic can be different people.

| Stage | Records available before fold exclusions | Why this sample |
|---|---|---|
| WR movement | 90 targeted and 1,682 untargeted routes, 77 WRs | Both teach how players move before release. An untargeted route supplies no catch label. |
| Catch model | 2,039 targets → 1,968 with cushion, 75 WRs | Release position is available even when arrival is missing. Observed nearest-defender gaps train the model. The simulation substitutes the tracked gap. |
| Flight and YAC | 252 tracked targets → 213 arrivals | Missing on 40.0% of misses and 3.0% of catches. Arrival-based training can overrepresent completions. YAC training uses catches only. |
| Two-timing test | 189 tracked targets → 130 initially open → 125 with cushion | 59 early and 66 later. Of these, 41 early and 45 later drew warnings. The 70 real waits used to test movement include four without cushion. |

The smallest pooled training folds had 1,266 movement routes, 1,460 catch targets to 62 WRs and 136 recorded arrivals. We tune logistic regularization and tree complexity in three receiver groups inside each outer training set. Training-only predictions calibrate the probability scale and select the weight on trees in the blend.

**Why these models?** Matching controls observed differences directly. A weighted regression adjusts for remaining context without letting frequent targets dominate. A straight line gives one path. Conditional density forests sample several plausible paths, retaining linked WR and defender movement. The flight model separates movement after release from movement while waiting. Monte Carlo averages nonlinear outcomes across these paths. More draws reduce numerical noise but cannot correct missing defenders.

A context-only forecast is identical at both timings. Adding separation tests whether space helps. The revised logistic model adds velocity and how far the receiver has run relative to the catch point. Boosting allows interactions. Segmented regression tests whether simple bends in those relationships suffice. Ridge shrinks unstable YAC coefficients in a small, correlated sample. The reported yardage error scores the combined pipeline. It does not establish that ridge is independently optimal.

## Model comparisons

### Can we forecast a shrinking gap?

A warning means the model expects the gap to shrink in the next half second. The receiver starts 2–5 yards from the tracked defender. A small loss of space can still leave room for a catch.

| [Movement test](WR_Quick_Throw_Separation.ipynb#Throwing-before-separation-shrinks) | Mean absolute gap error on 70 waits | What it assumes |
|---|---:|---|
| Unchanged gap | 1.059 yd | The distance stays fixed |
| Straight-line projection | 0.401 yd | Both players keep their current velocity |
| Tuned ridge regression | 0.395 yd | A weighted combination of movement features predicts the next gap |
| RFCDE | **0.313 yd** | Similar starts can produce several plausible movements |

Of 70 waits, 47 lost space. The model flagged 45 correctly, missed two and raised three false alarms. Precision was 45/48 (93.75%), recall 45/47 (95.74%) and accuracy 65/70 (92.86%). Straight-line motion found 44 losses. The forest’s gain over ridge was uncertain after adjustment (−0.002 to +0.176 yd). Across 267 waits including the 70, error fell from 0.384 to 0.329 yd (gain +0.055, adjusted interval +0.005 to +0.113). This exploratory result concerns movement only.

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

### How often was the catch forecast right?

Each of 43 held-out WRs contributed the same total weight. We averaged the two predictions for each target and scored only its actual release. Of 125 throws, 92 were caught (73.60% raw, 73.10% weighted). Even a model that always says “catch” looks accurate. ROC AUC measures how often a catch outranks a miss, counting ties as half. Accuracy uses a fixed 50% probability cutoff. Neither measures the benefit of changing the throw.

| Model | ROC AUC | Accuracy | Precision | Recall | Specificity |
|---|---:|---:|---:|---:|---:|
| Always catch | 0.500 | 73.10% | 73.10% | 100% | 0% |
| Original motion | 0.635 | 77.17% | 76.52% | 99.20% | 17.29% |
| Context only | 0.635 | 74.67% | 74.94% | 98.17% | 10.80% |
| Add release gap | 0.690 | 78.05% | 78.14% | 97.16% | 26.15% |
| Revised logistic | 0.714 | 78.00% | 79.44% | 94.30% | 33.71% |
| Boosted trees | 0.742 | 75.83% | 78.63% | 91.91% | 32.14% |
| Blend | 0.745 | 77.69% | 79.60% | 93.42% | 34.95% |
| Segmented logistic | 0.713 | 78.15% | 79.71% | 94.06% | 34.95% |

*Precision asks what fraction of predicted catches succeeded. Recall asks what fraction of catches were recognized. Specificity does the same for misses. These follow-up diagnostics did not change the original model selection rule.*

**Where it fails.** Counting passes directly, the revised model found 84 catches and 12 misses, with 21 false positives and 8 false negatives. Raw accuracy was 96/125 (76.80%) and AUC was 0.737. With equal WR weights, balanced accuracy averaged recall and specificity to give 64.00%. Mean predicted catch probability was 69.95% vs 73.10% observed. Log loss improved from 0.5759 to 0.5236 over the original model. The blend scored 0.5134. The revised model’s Brier improvement over the original was 0.0207, with a nominal p-value of 0.0299 and Holm-adjusted p-value of 0.2348.

**Uncertainty.** In 5,000 paired WR resamples with forecasts fixed, the revised model's 95% intervals were 0.575–0.849 for AUC and 68.69–86.37% for accuracy. Its 4.90-point accuracy advantage over always predicting a catch ranged from −1.51 to +12.21 points. The blend gained 0.0327 AUC over segmented regression (−0.0232 to +0.1006). None of these comparisons can score a pass that never happened.

**Why use probabilities?** A 51% prediction and a 95% prediction count equally in accuracy. Their expected yards differ sharply. Brier score and log loss reward assigning appropriate probabilities. The [notebook](WR_Quick_Throw_Separation.ipynb#Held-out-catch-predictions) includes calibration checks and the confusion counts for every model.

**Calibration check.** On 26 targets scored between 50% and 65%, the revised model averaged 58.28% vs 75.87% caught using the WR weights. On the 51 in the next band it predicted 74.17% vs 73.23%. An overall score can hide large errors in a subgroup.

**Separate release-only check.** With the actual release state supplied on all 1,968 targets, the blend scored 0.1849 Brier against 0.1874 for segmented regression. The 0.0025 gain again missed 0.005 and reversed in 2025. This larger check removes simulated movement error and still cannot test a delay. On the main 125-target task, the blend trailed segmented regression by 0.0003 when excluding shared games and defenders, by 0.0015 on transfer to 2024 and by 0.0107 on transfer to 2025.

### Did Combine tracking help?

On [86 warnings](ANALYSIS.md#can-combine-tracking-identify-who-benefits-most), we tested sensor inputs and interactions against official measurements and grades, including 100 shuffled profiles. Adding Gauntlet and dash speeds to boosted trees lowered Brier error from 0.16672 to 0.16635. The gain reversed in 2025. [Route drills](ANALYSIS.md#do-wr-route-drills-tell-us-who-benefits-from-throwing-early) scored 0.17155. NFL-only segmented regression did best at 0.16313. Adding sensors to a separate YAC tree model changed receiving-yard RMSE from 4.02 to 4.03 yards.

## Simulation checks

We simulated both timings on **41 quick throws to 26 receivers in 36 games** with warnings. Two timings × two repetitions × 512 movement draws × four flight draws × 41 throws yielded **335,872 simulated outcomes**. Those draws reuse the same 41 observations.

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
| [Change flight assumptions](WR_Quick_Throw_Separation.ipynb#Throw-now-or-wait-on-a-warning) | For 36 early arrivals the forest predicted 3.51 yd vs 1.97 observed. Mean absolute error was 1.56 yd vs 1.90 for a frozen gap. Adding relative velocity and a 0.3-second projection cut error to 0.55 with little change in catch accuracy. |
| [Change one input group](WR_Quick_Throw_Separation.ipynb#How-much-depends-on-keeping-the-target-depth-fixed) | Changing only the gap gave +6.46 percentage points for catches. Changing only receiver position and motion gave +3.90. Both players influence the gap. These estimates need not add up. |

## One real play

**1. Choose the play without using its outcome.** Among the 41 flagged early targets, take the one closest to the median predicted loss of space, breaking ties by game, play, receiver and defender IDs. The [notebook](WR_Quick_Throw_Separation.ipynb#One-real-play) finds this play again from the original records. We keep it even if a delayed throw looks implausible.

**2. Pause at 1.8 seconds.** An outside receiver runs an out against zone coverage. The recorded pre-snap cushion is 7.25 yards. Over the last half second, the distance to the same tracked defensive back falls from 5.18 to 3.92 yards. The play record supplies the route, coverage and four air yards in hindsight. The nearest tracked back may differ from the assigned defender.

![Six tracking frames and observed versus modeled separation for a four-yard out](figures/quick-throw-example.png)

*Left, positions every 0.1 seconds, with the receiver at the origin at release. Larger dots mark the final frame. Right, the filled circle is measured. Open diamonds are simulated means. Both arrival distances are forecasts.*

**3. Replay at 1.8 and 2.3 seconds.** The first forest forecasts a loss of 0.97 yards, enough to flag this play. The flight forest supplies arrival gaps. Revised logistic regression scores each release and ridge estimates the run after a catch. The same receiver stays the target at the same four-yard depth.

| Output | At 1.8 s | At 2.3 s | Early minus later |
|---|---:|---:|---:|
| Separation at release | 3.92 yd observed | 2.95 yd simulated | +0.97 yd |
| Estimated separation at arrival | 3.13 yd | 2.63 yd | +0.50 yd |
| Estimated catch probability | 72.37% | 54.17% | +18.20 points |
| Estimated YAC if caught | 2.65 yd | 2.68 yd | −0.03 yd |
| Expected yards per target | 4.81 | 3.62 | +1.20 yd |

*Average the product on each path before subtracting. The table reports catch-probability-weighted YAC, so 0.7237 × (4 + 2.65) gives about 4.81. Differences use unrounded forecasts.*

**4. Reveal the outcome.** The receiver caught the early throw for four yards with zero YAC. We cannot score the later throw. In all 1,024 delayed release draws the receiver was already more than one yard beyond the fixed catch depth. This example fails the depth check. Its modeled +1.20 yards could reflect an unrealistic alternative. It is excluded from the 32-play sensitivity test.

### What changes with playing time?

Only 15 of the 35 receivers with warnings appear at both timings. The replay compares each early target to itself under modeled delay. Weighting each target equally gives +10.66 points and +0.72 yards. Giving each WR equal weight gives +10.93 and +0.75. Leaving out one WR at a time keeps the modeled difference above +10.23 points and +0.69 yards. These checks still assume the same delayed option.

| Eligible opportunities | WRs who reached this many targets | WRs with a flagged early play inside their first N targets |
|---|---:|---:|
| 10 | 22 | 7 |
| 20 | 20 | 9 |
| 40 | 14 | 9 |

*The first column of counts restricts which replay WRs qualify. The second also cuts off each WR’s history at that target number. The small samples limit claims about players with fewer opportunities.*

On 18 unflagged quick throws, the same simulation favored waiting (early minus later −5.60 points and −0.53 yards). The model changes its answer with the situation. That pattern needs a test on real comparable plays. Of the 41 flagged throws, only 32 had at least 20% of delayed paths no more than one yard beyond the catch depth. Keeping only those paths on the same 32 plays reduced the advantage from +9.99 to +4.47 points and +0.70 to +0.32 yards.

## What is missing?

- **Comparable plays.** Four quick throws had a later example matching route, depth, career year and time shift. None also matched coverage and cushion within half a yard. Pressure could prevent the delayed throw.
- **Calibration.** Receivers caught 36 of 41 (87.80%) quick passes. With equal receiver weights, the observed 85.26% exceeded the forecast by 9.42 points. On 45 different later warnings, we predicted 54.21% versus 57.99% observed. The error on the unobserved alternative is unknown.
- **Defender identity.** The simulation follows one defender. On four quick throws the tracked and nearest gaps differed by over half a yard even at release.
- **Playing time.** Only 15 receivers had warnings at both timings. Seven to nine contributed when limiting exposure to the first 10, 20 or 40 targets. The 26 replay receivers fall below our 30-player minimum. Weighting cannot recover missing opportunities.

## Scientific and competition criteria

| Scientific requirement | Evidence and status | Remaining work |
|---|---|---|
| Fair prediction test | Receiver and play separation checked. Tuning stays inside training folds. The game and defender exclusion test reverses the blend’s gain. | Freeze the pipeline and assess calibration on unseen games and receivers. |
| Enough independent players | 26 replay WRs, with 14, 7 and 5 per draft class. Below our minimum of 30 overall and 10 per class. | Collect more comparable throws at both timings. |
| Reliable incremental value | The broader movement test favors the forest. Catch gains miss the 0.005 Brier threshold against segmented regression. No robust Combine gain. | Replicate movement separately and retest sensor features against NFL-only models. |
| Timing causes better outcomes | No fully comparable delayed throws for the 41 quick warnings. The alternative can become physically implausible. | Randomize timing cues and record failed attempts as well as releases. |

### NFL Big Data Bowl 2027

The [official evaluation](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/overview/evaluation) requires a Combine sensor link to regular-season performance and readable Markdown with visuals and an attached public Kaggle notebook. The sensor comparison is documented, with a negative result. The public notebook and final writeup are pending. The professor’s report is longer than the eventual entry, which should have at most 2,000 words and nine figures or tables combined.

| Judging area | What the project demonstrates | What remains |
|---|---|---|
| Football and originality (30%) | Compares two release times for the same target. A coach could review weekly clips where separation is forecast to fall. | Check whether the delayed pass remained possible and who actually covered the WR. |
| Data science (30%) | Benchmarks, held-out players, uncertainty, sensor removal and time checks. | Independent confirmation and a defensible comparison of release times. |
| Writing (20%) | Distinguishes observed gaps, predictive accuracy and simulated gains. | Condense to a single competition argument. |
| Visualization (20%) | Matched intervals, depth sensitivity and six measured frames with separate forecast symbols. | Select final figures and check readability in Kaggle. |

### Samsung Innovation Campus

The implementation demonstrates conditional distributions, calibrated classification, regularized regression, Monte Carlo integration and player-level uncertainty. The notebook exposes the mathematics, comparison code and a reproducible play. Under our stricter project standard, an advanced model must beat strong simple baselines and sensors must contribute. The movement result merits replication. The full timing proposal has yet to meet both conditions.

## Conclusion

Earlier throws found more space. We cannot establish that throwing earlier caused more catches or yards. A useful next application is video review of predicted losses of space. Check who closed the gap and whether the throw remained possible. The results do not support a timing rule or a Combine-based receiver ranking.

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
