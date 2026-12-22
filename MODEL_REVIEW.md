# Do quick throws create an offensive advantage?

[Printable report](Model_Review.pdf) · [Notebook](WR_Quick_Throw_Separation.ipynb) · [Study design](QUICK_THROW_PLAN.md) · [Detailed analyses](ANALYSIS.md)

**Should a coach tell the quarterback to throw half a second sooner when a defender is closing?** The early passes in our data were completed more often. They were also shorter. We found no reliable gain in team yards, and our models could not identify when changing the release time would improve both outcomes.

Consider a quarterback who can throw a short pass now or wait for a teammate farther downfield. A four-yard catch helps the completion rate. On third down with seven yards to go, it may still end the drive. We evaluate **completions per 100 decisions** and **net team yards per decision** separately.

## What the proposed tool would do

For a play under review, pause at the same instant for both choices. For example, use movement through 1.7 seconds after the snap to compare a throw at 1.8 seconds with one at 2.3. Show the likely change in space, catch probability and yards. Flag a play for review when the receiver may lose space. Withhold a timing recommendation when the data lack comparable examples.

The key difficulty is that we see only one choice on each play. An early throw may beat a closing defender. It may also be the quarterback's response to an opening that already exists.

## What we observed

We linked NFL Big Data Bowl 2027 regular-season game tracking to player participation by game, play and player. The schedule and roster identify rookie seasons. Frame timestamps locate the snap and release. Official Combine results, prospect grades and drill sensors let us check whether pre-draft measurements add information. A **target** is a pass aimed at a particular receiver, caught or missed. **Separation** is the distance to the nearest defender. We used no outside football data.

| Sample | Comparison | Finding |
|---|---|---|
| 380 targets to 37 rookie wide receivers (WRs), 2023–24 | Same WR, route, alignment and coverage. Quick meant 1.1–2.0 seconds after the snap versus 2.1–3.0. | Adjusting for starting space and game context, receivers had **0.77 more yards of separation** at release (95% interval +0.31 to +1.23). On 106 of 166 quick targets they had more room than their average on similar later throws. |
| 5,351 team passes in 581 games, 2023–25 | 1,962 releases at 1.6–2.0 seconds versus 3,389 exactly half a second later across five time pairs. The pass could go to anyone. | After adjustment, **72.67% versus 64.66%** were caught. The gap was +8.01 percentage points (99.17% interval +4.26 to +11.85). Early passes traveled 3.72 yards downfield on average versus 6.85. |
| 5,045 of those passes with comparable distances | Give both groups the same mix of pass distances within each time pair. | The gap fell from **+5.27 to +0.02 points** (95% interval −3.47 to +3.49). Final rates were 69.47% and 69.45%. |

![How matching the distance of the pass changes the gap](figures/completions-depth.png)

*Both rows use the same 5,045 passes. The +8.01 estimate uses the larger sample. Air yards measure how far downfield the target was. Waiting can change which pass is available, so matching distance may also remove a real consequence of waiting.*

## How the models compare the two choices

**1. Compare similar decisions.** Regularized logistic regression estimates how likely an early release was from the game situation, alignment, starting cushion, receiver movement and visible defenders. Plays where either timing was plausible get more weight. Separate completion models adjust for remaining measured differences. Giving equal weight to each receiver with both timings reduced the +8.01-point gap to +5.90 (99.17% interval −2.37 to +13.26). In the broader study, the model follows each decision to throw or hold so a sack or scramble during the wait still counts.

**2. Predict whether the opening will shrink.** A random forest for conditional density estimation (RFCDE) learns a range of likely receiver and defender positions from similar plays. On 70 real waits, the gap shrank after 45 of 48 warnings. A larger check using straight-line movement corrected by ridge regression found that only 32.2% of warnings ended with less than two yards of room. A receiver can lose space and still be open.

**3. Replay the same throw.** On 41 quick targets to 26 WRs with shrinking space, we kept the receiver, route and intended depth fixed. One forest simulated half a second of player movement. Another simulated how the gap changed during ball flight. Logistic regression predicted a catch from the expected release position, speed, direction and defender distance. Ridge regression estimated yards after a catch using the simulated arrival. Misses earned zero receiving yards.

> Expected receiving yards per target = catch probability × (air yards + expected yards after a catch).

| Equal weight per receiver | Throw now | Wait 0.5 seconds | Estimated early advantage |
|---|---:|---:|---:|
| Catch probability | 75.84% | 64.91% | +10.93 percentage points |
| Receiving yards per target | 5.724 | 4.978 | +0.747 yards |

*Differences use unrounded predictions. Two timings, two repetitions, 512 movement draws and four flight draws per path produced 335,872 scenarios from the same 41 plays.*

The model underestimated the observed early catch rate by **9.42 points** (85.26% with equal WR weight). No later throw matched every condition. On the same 32 plays with enough plausible delayed paths, removing paths where the receiver had already run more than a yard past the intended depth cut the estimated gain from **0.70 to 0.32 yards**.

**4. Let the quarterback change targets.** We started with 14,691 plays where the recorded pass, sack or scramble came after 1.5 seconds. We chose one visible rookie WR by a fixed rule before checking the target. Two separate forests averaged outcomes from similar plays under each timing. This allows other receivers, sacks and scrambles to affect team yardage.

| Team comparison | Extra completions per 100 decisions | Change in net yards per decision |
|---|---:|---:|
| Weight observed decisions to compare now versus waiting 0.5 seconds | +11.03 | −0.59 |
| Simulate whole plays using similar historical outcomes | +9.92 | −0.67 |
| Encourage earlier throws by doubling release odds, leaving later decisions open | +2.28 | −0.01 |

*The last row tests a smaller change in behavior using regression over successive decisions. The first row's 99.17% yardage interval spans −1.41 to +0.21. At one decision time, a single delayed play carried 20.4% of the weight. Earlier completions gained 7.50 yards on average versus 9.79 later. The 41-target replay measures one receiver's yards. This table measures what the offense gained.*

## Did advanced ML help?

We trained on other receivers and tested on entire receivers held out of training. We used five groups twice, with three inner groups to tune model settings. We checked shared games and defenders, earlier seasons predicting later ones, and uncertainty by resampling receivers and games separately. All three seasons had been explored. These are retrospective checks.

Logistic regression predicts a probability. Ridge regression predicts a number of yards. Boosted trees learn combinations of conditions that simpler models may miss.

A completion is 1 and an incompletion or interception is 0. **Brier error** averages the squared difference between the predicted probability and that result. **Yardage error** below is the average absolute miss in yards. Lower is better for both. We required improvements of 0.005 and 0.05 yards respectively.

| Test on real outcomes | Simpler model | Advanced model | Interpretation |
|---|---:|---:|---|
| Team completion on 5,351 attempts, using the same starting clock for both choices | Logistic regression 0.21321 | Boosted trees 0.21134 | Gain of 0.00186 fell short. |
| Net yards on those attempts using movement up to the frame before the actual throw | Flexible regression 5.3388 | Boosted trees 5.3044 | Gain of 0.0344 yards fell short. |
| Replay catch model, 1,968 available training targets and 125 held-out throws scored | Revised logistic 0.1726, flexible logistic 0.1696 | Boosted trees 0.1710, blend 0.1695 | The blend essentially tied flexible regression. The reported replay used the prespecified revised logistic model. |

**The key test was whether the advantage varies by situation.** We scored the same play twice with different timing inputs. After accounting for how likely the quarterback was to throw early, no model improved on a single average completion gap across the 5,351 passes. We cannot reliably tell a coach which situations benefit most.

### Why predict a catch before release?

We added this **separate diagnostic** to ask how much of a catch was predictable before the quarterback released the ball. We hid release time, final route, actual distance and outcome. At 1.5 seconds the model used down, field position, score, clock, alignment, starting cushion, WR speed, acceleration and visible defender movement.

Of the 5,351 passes, 1,072 went to the preselected WR. Those 71 receivers caught 660 (61.6%). The other targets included 389 incompletions and 23 interceptions. Untargeted routes never counted as drops.

- Histogram gradient boosting reduced Brier error from 0.21027 to **0.20290**, a **3.51%** reduction versus logistic regression. Its AUC of 0.719 means it ranked a catch above a miss in about 72% of pairs.
- The adjusted p-value against zero was 0.017 across ten comparisons with forecasts held fixed. Trees won 174 of 200 retraining runs, clearing 0.005 in only 88. Early passes were underpredicted by 3.9 percentage points, later ones overpredicted by 2.9.
- With release timing available in a different test, trees scored 0.19838 versus 0.20549 for logistic regression. That comparison was inconclusive after adjustment (p = 0.227).

The fixed-time forecast estimates one probability on a pass to that WR. It was never used to generate the two timing estimates. [View the prediction checks](figures/catch-at-15.png).

## What still prevents a recommendation?

- **Playing time.** Giving every receiver equal weight changed the estimated team yardage gap from −0.59 to +0.27. Only 21 WRs appeared at both timings with a shrinking window at a common decision time. We required 30. Only three were targeted at both timings.
- **Missing choices.** A defensive back was tracked on just 484 of 1,072 targets at 1.5 seconds. We lack a full view of the quarterback's reads and pressure. In two deliberately constructed simulations of one million plays each, the observed gap was about eight points both when timing helped and when quarterbacks simply picked easier passes early. Either explanation fits that statistic.
- **Combine value.** Adding tracked Gauntlet and dash speeds plus speed-out turn time and entry speed to tests and grades increased fixed-time Brier error from 0.20408 to 0.20444. Shuffled profiles did as well or better in 73 of 100 trials. On the 5,351 team passes the full model scored 0.21175 versus 0.21134 with NFL data alone. We have no dependable sensor advantage for a Big Data Bowl entry.

**Current use.** Review video of closing windows and examine why the quarterback released early. For Samsung Innovation Campus, the project demonstrates how to test a decision with predictive models, simulation and bias checks. A reliable timing recommendation remains an open question.

**Next test.** Freeze the models and check prediction quality on new games. For a causal test, randomly assign earlier or delayed release cues on comparable practice repetitions with the same quarterback, receiver, route and defense. Allow the quarterback to switch targets. Score every assigned play, including sacks and scrambles. Check whether the uncertainty ranges support at least **two extra completions per 100 decisions and 0.25 more net yards per play**, the study's coaching thresholds.

[Reproduce the results](WR_Quick_Throw_Separation.ipynb#Run-the-notebook) · [Competition data](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data)
