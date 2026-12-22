# Can we predict a catch before the quarterback throws?

**Model selection for Samsung Innovation Campus** · [Printable version](Model_Review.pdf) · [Notebook](WR_Quick_Throw_Separation.ipynb#Predicting-a-catch-before-release)

Use **histogram gradient boosting** as the working model for reviewing game video. Given only what we can measure by 1.5 seconds after the snap, it predicted catch probabilities better than logistic regression on receivers held out of training. Its advantage varied when we retrained it. We still need fresh games to confirm it.

## What would a coach do with it?

A coach wants to find promising plays that ended without a catch. Reviewing every pass takes time. The model gives each actual target a probability based on the start of the play. A coach can then inspect unexpected misses for a late read, a defender closing, poor ball placement or a route problem. The score cannot assign blame.

**Example from the test.** In the highest-scoring fifth, the model forecast an average catch probability of **83.1%**. Receivers caught **184 of 214 (86.0%)**. That leaves **30 clips** to review. The notebook builds this list locally in `fx_clips`. Whether the list saves coaches time still needs a user test.

## What did we train?

| Question | Definition |
|---|---|
| Task | Supervised binary classification. Estimate the probability of a catch **given that this receiver is targeted** on a pass released 1.6–2.5 seconds after the snap. The catch itself can happen later. |
| Data | NFL Big Data Bowl 2027. Rookie regular-season plays from 2023–25. One eligible wide receiver (WR) per play, chosen in a fixed ID order before checking who received the pass. |
| Target variable | 1 for a completion, 0 for an incompletion or interception. Of **1,072 targets** to **71 WRs** in **416 games**, 660 were caught (61.6%), 389 were incomplete and 23 intercepted. Untargeted routes are excluded from this score. |
| Game inputs | Down, distance to a first down, field position, quarter, clock, score, slot or outside alignment, motion and pre-snap cushion (the starting distance to the assigned defender). |
| Movement inputs | WR depth, distance to the sideline, speed, direction and acceleration from tracking at 1.0, 1.2 and 1.5 seconds. Relative position and velocity of the nearest tracked defensive back (DB) when available. |
| Separate Combine test | Add 12 body measurements and official tests, three prospect grades, then sensor speeds in the Gauntlet and 40-yard dash, time to turn and entry speed on the speed-out drill. |
| Excluded from prediction | Player and team IDs, actual target, release time, air yards, final route and coverage labels, pressure attribution, future movement and play outcome. The target and release time define which plays we evaluate. |

Logistic regression is a simple reference for a yes/no outcome. A second regression allows curved relationships. The tree model learns combinations of conditions, such as how speed and space work together at different depths. We fitted 35 small trees in sequence, tuning their size within the training data. The model name in scikit-learn is `HistGradientBoostingClassifier`.

## Which model worked best?

All rows use the same 1,072 targets. **Brier error** is the mean squared difference between the forecast and the 0/1 outcome. Lower is better. A forecast of 80% costs 0.04 for a catch and 0.64 for a miss. **AUC** measures how often a catch ranks above a non-catch in a randomly chosen pair. Higher is better.

| Model and inputs | Brier error | AUC |
|---|---:|---:|
| Average catch rate in training | 0.23683 | — |
| Boosted trees, game context only | 0.21991 | 0.652 |
| Logistic regression, context and NFL movement | 0.21027 | 0.695 |
| Flexible logistic regression, same inputs | 0.21038 | 0.694 |
| **Boosted trees, context and NFL movement** | **0.20290** | **0.719** |
| Same trees plus official tests and grades | 0.20408 | 0.717 |
| Same trees plus tests, grades and all four sensor measures | 0.20444 | 0.715 |

![Forecast and observed catch rates by group, alongside reductions in Brier error from NFL movement, boosted trees and Combine sensors](figures/catch-at-15.png)

*Left, each group contains 214 or 215 targets from receivers held out of training. Right, each line shows a nominal 95% range from resampling receivers and games separately, keeping predictions fixed. The comparisons add movement to context, change regression to trees on identical NFL inputs, then add sensors to the model with tests and grades. The dashed line marks the study's minimum useful improvement.*

**Tree advantage.** Trees reduced error by **0.00737 (3.51%)** versus logistic regression. The range was +0.00242 to +0.01231. The adjusted p-value was 0.017 against zero across ten planned comparisons. The estimate cleared our 0.005 target, but the range includes smaller gains. Log loss, which penalizes confident mistakes, fell from 0.608 to 0.591.

**How much does the training sample matter?** We retrained on 200 resampled sets of receivers with tuning settings fixed. Trees beat regression in **174/200** runs and met the 0.005 threshold in **88/200**. The middle 95% of gains ran from −0.00322 to +0.01341. This is why the selection is provisional.

**Combine contribution.** Adding sensors to official tests and grades increased error by 0.00036. Shuffled profiles did as well or better in **73/100** trials. Only **1/200** refits reached the sensor improvement target. The proposed Big Data Bowl entry still lacks convincing evidence that these Combine measurements improve NFL predictions.

## How did we check for bias?

| Risk | What we checked and what remains |
|---|---|
| Memorizing a receiver | Two rounds of five folds held out whole receivers. Three inner folds selected settings. Missing values and scaling were fitted in training. Separate exclusions of shared games or tracked DBs preserved the tree lead. |
| Playing time | WRs had 1–72 targets, median 10. Equal weight per WR gave Brier 0.19261 for trees versus 0.20361 for regression. Trees also led on each WR's first 10 and first 20 targets. Only four WRs had 40. Players without targets cannot receive an execution grade. |
| Incomplete defense | A DB was visible on **484/1,072** targets. Trees led with and without a tracked DB. The nearest tracked DB may be different from the player responsible for coverage. Removing cushion and its missing flag also left trees ahead, 0.20986 versus 0.21744. |
| Errors hidden by averages | The model forecast 61.64% versus 61.57% observed overall. For releases at 1.6–2.0 seconds it forecast 66.9% versus 70.9% observed. For 2.1–2.5 seconds it forecast 57.9% versus 55.0%. The model needs checking within each timing group. |
| Season changes | Training on prior seasons only, trees beat regression in 2024 (0.20378 vs. 0.21327) and 2025 (0.20034 vs. 0.21040). Both seasons had been explored. These checks are retrospective. |

**What if we don't know who will get the ball?** Across 14,691 eligible plays with 79 rookie WRs, only 7.30% had a pass released to the selected WR in the next second. Only 4.49% ended in that specific catch. A separate model predicted this event directly. Its highest-scoring 10% contained **233 catches in 1,470 plays (15.85%)**. It barely beat direct regression on error (0.04065 vs. 0.04079). We also estimated the chance of a target and multiplied by the chance of a catch given a target (0.04073). An untargeted route counts as no such event, never as a drop. These scores answer a different question from the 61.6% catch rate.

## Can the simulation tell a quarterback to throw sooner?

Earlier passes had **0.77 more yards of separation** at release on 380 comparable targets. A different study of 5,351 team passes found an adjusted completion gap of **+8.01 percentage points**. On the same 5,045 passes with comparable distances, balancing air yards reduced the gap from **+5.27 to +0.02 points**. An earlier release may itself change the available distance. Neither comparison establishes a reliable gain in net yards.

The separate replay used a random forest for conditional density estimation (RFCDE) to generate plausible movement and ball flight, then logistic regression to estimate catches. For **41 quick targets** with shrinking space, 335,872 simulated flights favored throwing now over waiting half a second by **10.93 points and 0.75 receiving yards per target**. It assumed the same receiver and depth stayed available. No observed delayed throw matched every condition. On the actual quick throws it predicted 75.84% versus 85.26% observed with equal WR weight.

Those simulations reuse 41 real plays. The quarterback may already have seen a window that the tracking missed. An accurate forecast of an observed pass still leaves the outcome of waiting unknown.

## What would settle the remaining questions?

1. **Model selection.** Freeze the feature list, training procedure and 0.005 improvement threshold. Test on previously unseen receivers in a new season, check calibration by timing and playing time, and report uncertainty after retraining. Keep regression if the advantage fails to transfer.
2. **Usefulness.** Give coaches equally sized sets of model-selected and randomly sampled misses. Hide which list is which. Compare actionable findings per hour and agreement between reviewers.
3. **Release timing.** Randomly assign earlier or later release instructions on comparable practice repetitions. Balance quarterback, receiver, route and defense. Count every assigned play, including interceptions, sacks and scrambles. Compare completions and net yards per play before proposing a timing rule.

[Run the notebook](WR_Quick_Throw_Separation.ipynb#Run-the-notebook) · [Earlier timing and simulation evidence](ANALYSIS.md) · [Competition data](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data)
