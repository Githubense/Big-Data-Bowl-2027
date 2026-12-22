# Do quick throws help the intended receiver?

[Printable report](Model_Review.pdf) · [Notebook](WR_Quick_Throw_Separation.ipynb) · [Observed comparisons](ANALYSIS.md#quick-throws-across-three-seasons) · [Replay checks](ANALYSIS.md#does-a-better-catch-model-change-the-result)

**The decision.** A quarterback plans to throw to a wide receiver (WR). The receiver appears open, but the defender may close the gap. Would releasing the ball now instead of half a second later help that receiver catch it or gain more yards?

**The proposal.** Use random forests for conditional density estimation (RFCDE) to simulate player movement, logistic regression to estimate catches and ridge regression to estimate yards after a catch. A coach could use the results to select plays for video review. The evidence is too weak to recommend a release time.

**What we found.** Earlier throws found the same receivers with 1.52 yards more space on comparable routes. The catch and yardage differences were uncertain. In a separate set of plays with a predicted loss of space, the simulation favored throwing now. No delayed pass met all our matching conditions.

**Why we need a simulation.** If the ball leaves at 1.8 seconds, we can observe the result. The next half second of tracking shows how the players responded to a ball already in flight. It cannot tell us how they would have moved if the quarterback had waited until 2.3 seconds. We simulate that missing possibility and check the model on real plays where the quarterback waited.

## 1. Does more room mean more catches?

We used the [NFL Big Data Bowl 2027 data](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data). Game, play and player IDs connect the schedule, player records, routes, outcomes and tracking positions recorded every tenth of a second. The half-second comparison uses regular-season outs, slants and hitches. A **target** is any pass aimed at the receiver. A miss or interception contributes zero receiving yards. We never score an untargeted route as a drop.

**Starting space matters.** In a first study of 380 targets to 37 rookie WRs in 2023–24, we compared the same receiver, route, alignment and coverage. On 106 of 166 quick targets (63.9%), the receiver had more room at release than his average on similar later throws. After accounting for starting space and game context, the difference was **+0.77 yards** (95% interval +0.31 to +1.23).

![Separation before and after accounting for starting space](figures/matched-separation.png)

*The first study compared releases at 1.1–2.0 seconds versus 2.1–3.0. Cushion is the distance to the assigned defender at the snap. Separation is the distance to the nearest defender at release. The +0.39 yards is extra starting space across 2,286 routes, including untargeted routes.*

**A stricter timing comparison.** Across 2023–25 we grouped passes with release times exactly 0.5 seconds apart, matching route, air yards (distance downfield), season and career year. We included rookies and returning WRs. Across 767 matched targets (429 early and 338 later), the weighted catch rates were 75.84% and 75.11%. Receiving yards averaged 5.62 and 6.05 per target. We then required the same receiver, leaving 46 early and 52 later targets in 85 games.

| Same receiver, 98 targets to 20 WRs | Early | Later | Early minus later | 95% interval |
|---|---:|---:|---:|---:|
| Separation at release | 4.42 yd | 2.90 yd | **+1.52 yd** | +0.56 to +2.47 |
| Catch rate | 80.40% | 77.41% | **+2.99 points** | −6.69 to +12.47 |
| Receiving yards per target | 5.84 | 6.22 | **−0.38 yd** | −1.69 to +0.86 |

![More space on earlier throws, with no clear increase in catches or yards](figures/receiver-timing.png)

*Early means 1.6–2.0 seconds after the snap. Later means 2.1–2.5. The rows apply separate filters to the first row. We weighted by receiver before balancing the matched groups and resampled receivers 5,000 times. Starting cushion and coverage can still differ in the highlighted comparison. These are exploratory intervals.*

The +0.77 and +1.52 estimates use different time ranges and matching rules. Neither shows that throwing early created space. A quarterback may choose an early release because he sees an opening. The catch and yardage intervals allow both gains and losses. In another check on 436 catches matched by route and depth, removing one 80-yard gain cut the apparent advantage after the catch from 0.44 to 0.01 yards.

## 2. Which model would we use?

Use the **receiver and defender replay** to estimate two outcomes for the same intended pass. A timing advantage has no observed training label. We train each stage on a measurable outcome and subtract the delayed forecast from the immediate forecast.

| Stage and model | Predictors | What it learns and why |
|---|---|---|
| Half-second movement · 128-tree RFCDE | Time since snap, receiver depth, sideline distance, relative positions, velocities, acceleration and closing speed | How the gap departs from straight-line motion. Similar starts can lead to different turns, so we sample several possible paths. |
| Movement during flight · 500-tree RFCDE | Route, intended depth, slot or outside alignment and relative position at release | How the players move relative to each other between release and arrival. This supplies a simulated arrival gap for the yardage model. |
| Catch · regularized logistic regression | Separation, receiver speed and direction, distance from intended depth, sideline distance and play context | A completed target scores 1, an incompletion or interception 0. Logistic regression converts these observations into a probability. |
| Yards after catch · ridge regression | Play context plus release and arrival gaps | Learns yards after the catch on completed passes. Ridge limits the influence of noisy or correlated inputs. Predicted gains are capped at the goal line. |

Play context includes route, air yards, alignment, down, yards to go, distance to the goal, motion, coverage, starting cushion and career year. We hold those conditions fixed. The recorded pass depth and coverage are retrospective assumptions. We cannot know whether the same throw would remain available after waiting.

**What changes between forecasts?** The current positions are observed. For the delayed throw the model simulates both players moving for half a second. The final catch model uses the resulting release position and movement. It never sees ball arrival or a label saying “early.” The replay can estimate a benefit through movement only. It cannot isolate a separate effect of timing unrelated to movement.

> Expected receiving yards per target = probability of a catch × (air yards + expected yards after a catch).

For example, a five-yard pass with a 70% catch probability and three expected yards after the catch is worth 0.70 × (5 + 3) = 5.6 expected yards. If waiting reduces the catch probability to 60% but raises the expected run to five yards, waiting is worth 6.0 yards. In this illustration, throwing now helps catches and costs 0.4 yards per target.

For each timing we average over simulated paths, then plays within each receiver, then receivers. The difference in catch probability is reported in percentage points. The difference in expected receiving yards is reported per target.

## 3. How did we train and evaluate it?

We ran two rounds of five-fold validation by receiver. Training excluded the held-out WRs and their plays. We used three groups within each training set to select regression penalties and tune the comparison models. We also removed shared games and tracked defenders in a stricter check and trained on earlier seasons to predict later ones. All three seasons had already been explored.

- **Movement.** The delay model used a pool of 1,772 routes, including untargeted routes. Flight training required a recorded arrival. We compared against straight-line movement, ridge regression and a gap frozen at release.
- **Catches.** The revised logistic model used a pool of 1,968 targets to 75 WRs with recorded starting cushion. The smallest training split in the main test had 1,460 targets to 62 WRs. It used release information because arrival was missing on 34 of 85 misses versus 5 of 167 catches in the original tracked sample. Selecting only recorded arrivals would favor catches.
- **Testing.** We could track the defender on 130 eligible targets, 60 early and 70 later. Five lacked starting cushion, including three later passes with warnings. That left 125 targets to 43 held-out WRs, including 41 quick and 45 later warnings. This sample was selected separately from the 98 matched targets.

A **warning** means the model expected the gap to the same defender to shrink over the next half second. On a real later throw we started the forecast half a second before release. We could then compare the simulated gap, catch probability and receiving yards with what happened. On an early throw we can check only the immediate choice.

| Test on real plays | Result | Interpretation |
|---|---|---|
| Gap after a 0.5-second wait | On 70 waits, mean absolute error was 0.313 yd for RFCDE, 0.401 for straight-line motion and 0.395 for ridge. | The gap shrank after 45 of 48 warnings. Two losses were missed. A shrinking gap can still leave room. The improvement over ridge was uncertain after adjusting for multiple tests (−0.002 to +0.176 yd). |
| Distance at arrival | On 36 quick warnings with recorded arrivals, the forecast averaged 3.51 yd versus 1.97 observed. | Mean absolute error fell from 1.90 yd with a frozen gap to 1.56 yd. The model still overestimated space. |
| Catch probability | On 125 throws, Brier error fell from 0.1933 for the original model to 0.1726 for revised logistic regression. | Brier is the mean squared difference between a probability and the 0/1 outcome. Lower is better. |
| Receiving yards | On the same throws, root mean squared error fell from 4.63 to 4.40 yards. | Large misses count more. This tests predictions for the observed throw only. |

**Did advanced ML win?** No model cleared all the requirements. We required at least a 0.005 reduction in Brier error against the strongest simpler model, no increase in log loss (a penalty for confident mistakes), corrected statistical evidence and consistent results across seasons and exclusion checks. We compared each receiver's prediction errors using 5,000 resamples and 20,000 random sign changes. None of the nine primary comparisons passed Holm's correction for multiple tests. Even the revised logistic model's improvement over the original had an adjusted p-value of 0.235.

We tested gradient boosting for interactions, a separate flexible logistic regression for changes in slope and a blend of boosting and regression. On the 125 targets their Brier errors were 0.1710, 0.1696 and 0.1695 respectively. The blend's 0.0001 gain over flexible regression was below the 0.005 requirement. Its 95% interval was −0.0093 to +0.0096. The blend also scored worse than flexible regression in both season checks. We retain the prespecified revised logistic model for reporting the replay. Selecting whichever model produced the biggest estimated advantage would bias the result.

**Did Combine tracking help?** On the 86 warnings, adding Gauntlet and dash speeds to boosted trees with official measurements and grades lowered error from 0.16672 to 0.16635. The gain reversed in 2025. Substituting route-drill mechanics raised error to 0.17155. Flexible logistic regression using NFL data alone scored 0.16313. We found no reliable sensor advantage for ranking receivers.

## 4. What did the replay estimate?

We followed the same tracked defender, initially 2–5 yards from the WR. On **41 quick throws to 26 WRs** with a warning, we simulated both release choices.

| Model estimate | Throw now | Wait 0.5 seconds | Early advantage |
|---|---:|---:|---:|
| Catch probability | 75.84% | 64.91% | +10.93 percentage points |
| Receiving yards per target | 5.724 | 4.978 | +0.747 yd |

*Differences use unrounded forecasts. Two timings × two repetitions × 512 movement paths × four flight draws × 41 throws produced 335,872 simulated outcomes. The evidence still comes from 41 throws. Across 200 receiver-weighted refits, the middle 97.5% of gains ranged from +6.99 to +16.50 points and +0.41 to +1.17 yards. These ranges measure variation under the same assumptions.*

![Real catch prediction errors and the effect of restricting the simulated paths](figures/catch-replay.png)

*Left, predictions on observed throws. Right, on the same 32 quick throws, removing delayed paths where the receiver ran more than a yard past the intended depth cut the logistic estimate from 10.0 to 4.5 points. The yardage gain fell from 0.70 to 0.32.*

**Where does the simulated catch advantage come from?** We repeated the forecast changing one group of inputs at a time. Allowing only the gap to change gave +6.46 percentage points. Allowing only receiver position and movement to change gave +3.90 points. Both players can change the gap, so the first number cannot be credited to the defender alone. These checks need not add up to the full estimate because the model converts inputs to probabilities nonlinearly.

**Why the replay is inconclusive**

- **Calibration.** Receivers caught 36 of 41 quick targets. Giving each WR equal weight produced an observed rate of 85.26%. The model underestimated it by 9.42 points. On the 45 real later warnings, it predicted 54.21% against 57.99% observed. These were different plays. We cannot use either error to correct the unobserved delay.
- **Which defender?** The catch model learned from the distance to the nearest defender. The simulation follows one tracked defender, who may cease to be nearest. On four of the 41 throws the gaps differed by over half a yard even at release.
- **Comparable opportunities.** Of the 41 quick throws, only four had a later example at the same route, depth, career year and exact time shift. None also matched coverage and starting cushion within half a yard. Only 15 WRs had warnings at both timings. The 26 replay WRs fall below our 30-player minimum.
- **Playing time.** We checked minimum exposure and the first 10, 20 and 40 targets separately. Only seven to nine WRs contributed to the early exposure checks. Equal weighting reduces the influence of frequent targets. It cannot recover the chances a player never received.
- **Selection.** We selected the 41 throws because the model expected space to shrink. On 18 quick throws without a warning, the same model favored waiting by 0.53 yards. Both are model predictions. Neither validates a timing rule.

## 5. What can a coach use?

Review flagged plays to see whether the defender closed, the receiver moved toward the defender or the intended pass became difficult to deliver. We can forecast a loss of space more confidently than its value in yards.

**Next test.** Freeze the models before evaluating a new season. In practice, randomly assign earlier or later release cues across repeated plays with the same quarterback, intended receiver, route, depth and coverage. Record every assigned repetition, including a missed throw or one that became impossible. Compare catches and receiving yards per assigned opportunity, with uncertainty by receiver. Set the minimum useful gain and sample size before the drill. A new season can test prediction accuracy. Random assignment would test whether acting on the warning helps under the practice conditions.

[Reproduce the study](WR_Quick_Throw_Separation.ipynb#Run-the-notebook) · [Inspect the simulation](WR_Quick_Throw_Separation.ipynb#Retesting-the-catch-model-on-shrinking-windows) · [Review the drill tests](WR_Quick_Throw_Separation.ipynb#Can-route-drills-predict-who-gains-from-a-quicker-release)
