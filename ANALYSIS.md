# Quick throws and receiver separation

**Would the same receiver benefit if the quarterback threw half a second earlier?** In the [matched passes](#quick-throws-across-three-seasons), early throws found receivers with more room. We could not establish that the timing improved catches or receiving yards. The [replay](#does-a-better-catch-model-change-the-result) estimates the alternative under assumptions about the defender and the pass remaining available.

[Detailed report](MODEL_REVIEW.md) · [Model comparisons](MODEL_REVIEW.md#model-comparisons) · [Notebook](WR_Quick_Throw_Separation.ipynb) · [Combine tests](#can-combine-tracking-identify-who-benefits-most)

This research log keeps earlier model versions and separate studies for reference. The [final section](#does-throwing-earlier-help-the-offense) covers a different decision where the quarterback could choose another target.

## What we found

**1. Receivers had 0.57 yards more room on quick throws.** Average separation at release was 3.82 yards on quick throws and 3.24 on later throws. Outs showed the largest difference (1.02 yards).

![Quick throws showed more separation on outs, hitches and slants.](figures/separation-by-route.png)

*Figure 1. Of 739 passes to rookie wide receivers in the 2023 and 2024 regular seasons, 279 were quick (1.1–2.0 seconds after the snap) and 460 were later (2.1–3.0 seconds). Differences use unrounded averages.*

**2. The gap persisted on comparable plays.** We matched receiver, route, alignment and coverage type. After adjusting for starting space and play context, intended receivers had **0.77 yards more separation** on quick throws.

![Adjusted separation was 0.77 yards greater for intended targets and 0.71 yards greater across all comparable routes.](figures/matched-separation.png)

*Figure 2. Circles show 380 passes to 37 receivers. Squares include all 2,286 comparable routes by 48 receivers, even when the pass went elsewhere. Lines show 95% confidence intervals.*

## How often did receivers have more room?

We compared each quick route with that receiver’s average on matching later throws. For targets, we compared only passes to that receiver.

| Quick throws | More room at the snap | More room at release |
|---|---:|---:|
| All comparable routes | 452/840 (53.8%) | 499/840 (59.4%) |
| Distinct plays | 442/822 (53.8%) | 490/822 (59.6%) |
| Intended targets only | 96/166 (57.8%) | 106/166 (63.9%) |

*We use the primary defender at the snap and the nearest defender at release. A play counts once per column if any comparable receiver had extra room.*

After accounting for how often each receiver played, the average starting gap was **0.39 yards (6.5%) larger** across comparable routes and **0.85 yards (14.9%) larger** for intended targets. On **399 of 822 quick plays (48.5%)**, at least one receiver started with 0.39 extra yards or more.

## Why the starting gap matters

With extra space at the snap, intended receivers had more room at release on **75 of 96 plays (78.1%)**. Without that head start, they did on **31 of 70 (44.3%)**.

The QB may have thrown sooner because he saw an opening. To test whether he used it well, we need to compare what happens from the same point in the play. Waiting could mean a sack, a scramble or a completion to someone else. Comparing only passes to the original WR leaves those possibilities out.

## Did receivers gain more yards after the catch?

Matching by route and exact air yards left 436 catches. Quick throws averaged **3.57 yards after the catch** versus **3.13** on later throws. One four-yard hitch turned into an 80-yard gain. Leaving it out reduced the difference from **0.44 yards to 0.01**. The [separation test](WR_Quick_Throw_Separation.ipynb#Yards-after-the-catch) found no reliable link between extra space at release and a longer run.

## Did space at the catch matter more?

Only **42 catches by 21 receivers** still matched by route and depth when we required tracking for the defender closest at release. An untracked defender could have been closer at the catch.

![On quick throws the gap to the tracked defender was larger at release and smaller at the catch. The YAC difference reversed after omitting one long run.](figures/catch-gap-yac.png)

*Figure 3. Left, distance to the same defender through 17 quick and 25 later throws. Right, the difference in yards after the catch (YAC). Horizontal lines show 95% intervals from resampling receivers.*

Each extra yard from that defender at the catch corresponded to **0.40 more YAC** overall (95% interval −0.12 to +1.23). The [catch analysis](WR_Quick_Throw_Separation.ipynb#Separation-at-the-catch) found no clear evidence of a stronger link on quick throws. Omitting one 29-yard run reversed the average YAC difference.

## Who closed the gap?

Quick passes left the quarterback’s hand earlier, but flight times were similar (0.86 vs 0.83 seconds). From release to catch, the gap shrank on 14 of 17 quick throws. **The defender did more of the closing on 12 of those 14.**

![On a five-yard out the defender accounted for most of the closing. On a five-yard slant the receiver did.](figures/who-closed.png)

*Figure 4. Two quick throws with similar losses of space. Arrows follow actual player movement, with the offense moving right. The statistical comparison matches the same route and air yards.*

Defender movement closed about three yards in both groups. Receiver movement opened **0.84 yards on quick throws versus 3.13 on later throws**. That explains most of the difference in these 42 catches. The [movement analysis](WR_Quick_Throw_Separation.ipynb#Closing-the-gap) cannot tell us when defenders recognized the throw.

## Was the receiver still making his break?

We estimated when the receiver finished turning on an out or slant, or slowed down on a hitch. Across 330 catches matched by route and exact air yards, **69.5% of quick throws and 51.4% of later throws** came before that point.

![Quick throws more often came before the estimated end of the break. The timing difference was smaller in the 37 catches with defender tracking.](figures/route-break.png)

*Figure 5. Left, percentages adjusted to the same mix of routes and air yards. Right, the 37 catches by 19 receivers with a detectable break and the same defender tracked from release to catch. Lines show 95% intervals from resampling receivers.*

On those 37 catches, accounting for [break timing](WR_Quick_Throw_Separation.ipynb#Route-break-timing) barely changed the extra space lost on quick throws, from **2.24 to 2.30 yards**. We measured 0.41 of the 2.24 yards before the estimated end of the break and 1.83 afterward. Both estimates are uncertain. We can’t establish that throwing during the break explains the loss of space.

## Is a quick throw better than waiting half a second?

**We found no reliable advantage.** On 372 real targets, quick throws averaged 5.81 receiving yards versus 5.54 for later throws. We matched the route and exact air yards, then compared each release time from 1.6 to 2.0 seconds with one exactly half a second later. The estimated gain of 0.27 yards had a 95% interval from −1.36 to +1.68.

We adapted [Ghostbusters](https://github.com/lucca-ferraz/nflbigdatabowl2026) and [NFL Ghosts](https://github.com/ryurko/nfl-ghosts) to simulate both choices on the same quick targets. We estimated where the receiver and defender would be relative to each other, the chance of a catch and the yards available afterward.

| Simulation on 19 quick targets | Throw now | Wait 0.5 s |
|---|---:|---:|
| Catch probability | 68.96% | 68.05% |
| Expected YAC if caught | 2.40 | 2.54 |
| Expected receiving yards per target | 5.38 | 5.40 |

![The real comparison and the simulation give small differences in opposite directions. Both ranges cross zero.](figures/throw-now-or-wait.png)

*Figure 6. The real comparison covers 49 receivers. The simulation covers 16 with a nearby tracked defender and a later comparison on the same route at the same depth. Lines show the middle 95% of receiver resamples for real throws and of model refits for the simulation. Differences use unrounded averages. Failed targets earn zero receiving yards.*

The middle 95% of 200 model refits ranged from **0.56 yards in favor of waiting to 0.75 yards in favor of throwing now**.

[Why only 19 quick throws?](WR_Quick_Throw_Separation.ipynb#Why-only-19-quick-throws) Of 257 quick targets, 29 had a tracked defensive back within five yards. Nineteen also had a later comparison on the same route at the same depth. Five matched the exact half-second delay.

Pooling 2023–25 rookies raised those last two counts to **34 and 7**. None of the seven also matched man or zone coverage and starting cushion within half a yard. The simulation above uses the original 19. The [expanded comparison](#quick-throws-across-three-seasons) includes returning receivers.

On 64 real throws, a [simpler model](WR_Quick_Throw_Separation.ipynb#Throw-now-or-wait) using route, depth, alignment and time had smaller squared errors for catch probability and receiving yards. The simulation assumes the quarterback can still throw to the same receiver at the same depth after waiting. It cannot tell us if pressure would have prevented the pass.

## Could the quarterback be seeing an earlier break?

We added 2025 rookies and compared throws within each season. On 337 matched targets with complete information, quick throws still had **0.95 yards more space at release** after accounting for starting cushion, coverage, receiver movement and play context. The estimated change in receiving yards per target was **−0.08** (95% interval −1.81 to +1.35).

Man coverage gave us a lead. Imagine two five-yard slants, one thrown at 1.8 seconds and one at 2.3. We checked both receivers at **1.8 seconds** to see what the quarterback could have seen at the earlier decision.

![At the earlier decision, the receiver had exited the break on 17 of 34 quick targets and 2 of 23 later targets in man coverage.](figures/man-coverage.png)

*Figure 7. The 57 targets match on season, route, air yards and a half-second difference in release time. Left, raw counts using an estimated turn or stop. Right, receiver-weighted differences with 95% intervals from 5,000 receiver resamples.*

The apparent gain on quick throws fell from **2.09 to 0.57 yards per target** after accounting for the break. Both estimates are uncertain. The quarterback may have thrown sooner because the receiver was already turning. Only four targets still matched when we required the same receiver. In zone coverage, the estimate was −0.61 yards across 212 matched targets. We couldn't establish that the benefit differed by coverage.

We also [held the throw fixed and simulated alternative defender positions](WR_Quick_Throw_Separation.ipynb#What-the-defender-simulation-can-tell-us). Only eight throws matched on timing, route, season and depth when we required the visible defender at arrival to match the nearest distance at release. That's too few to separate individual receiver and defender effects reliably.

## Does throwing right after the break gain more yards against man coverage?

We compared throws 0–0.2 seconds after the receiver’s estimated turn or stop with throws 0.3–0.7 seconds afterward. On 76 targets matched by route and exact air yards, the immediate throws had **1.03 more yards of space at release**. Receivers caught 64% versus 56% of targets, but gained 2.07 fewer yards after the catch per target.

![Throws within 0.2 seconds of the estimated break averaged 5.19 yards per target versus 6.89 for throws 0.3 to 0.7 seconds later. The difference changed direction for delays exactly half a second apart.](figures/after-break.png)

*Figure 8. Of 288 targets against man coverage, 97 had a detectable break by release. We matched 76 targets by 35 receivers, including 72 slants. Misses count as zero. Lines show 95% intervals from 5,000 receiver resamples.*

The [main comparison](WR_Quick_Throw_Separation.ipynb#Throwing-after-the-break) favored waiting by 1.70 yards per target. Comparing delays exactly half a second apart favored throwing immediately by 1.95 yards on 42 targets. **Neither result is precise enough to recommend a throw time.**

## Does the extra space hold up with similar starting cushion?

No pair matched the same route, air yards and exact pre-snap cushion. Allowing up to half a yard of difference left **37 targets by 22 receivers**, all on slants of 5–8 air yards.

![The separation difference dropped from 1.03 yards to 0.36 on the 37 comparable targets, then to 0.26 after matching starting cushion. YAC per target showed no clear advantage.](figures/matched-cushion.png)

*Figure 9. Immediate throws came within 0.2 seconds of the estimated break, later throws 0.3–0.7 seconds afterward. The last two rows use the same 37 targets. Lines show 95% intervals from 5,000 receiver resamples. Incomplete passes and interceptions count as zero YAC.*

Most of the drop came from which plays still qualified. Matching cushion on those same plays changed the separation estimate by only 0.10 yards. The remaining **0.26 yards** is too uncertain to call an advantage.

Immediate throws averaged **2.49 YAC per target versus 3.14** for later throws. When we [matched catches with catches](WR_Quick_Throw_Separation.ipynb#Matching-pre-snap-cushion), only 17 remained. They averaged **3.28 versus 7.53 YAC per catch**. Neither comparison gives a reliable reason to prefer one throw time.

## Did the extra catches make up for the lower YAC?

**Only when we counted throws recorded in the same frame as the break.** All seven were caught. With one frame every 0.1 seconds, we can’t tell whether the receiver finished his break before those throws.

On the original 37 targets, immediate catches averaged 9.85 receiving yards. To match the later group's 6.00 yards per target, receivers needed to catch **60.9%** of the immediate throws. They caught **77.0%** after weighting. The extra completions earned 2.24 more yards through the air per target, enough to cover 0.65 fewer YAC.

![Including same-frame throws gave 1.59 more yards per target. Requiring the release to come at least one frame later gave 1.81 fewer. Both intervals cross zero.](figures/catch-offset.png)

*Figure 10. We matched slants at the same air yards with pre-snap cushion within half a yard. The orange mark shows the catch rate needed to tie later throws at the observed yards per immediate catch. Each row uses the same targets for catch rate and yardage within that comparison. Lines show 95% intervals from resampling receivers.*

When we [removed same-frame throws and matched again](WR_Quick_Throw_Separation.ipynb#Catch-rate-and-receiving-yards), 28 targets remained. The immediate group caught 61.0% and needed 83.0% to break even. Using each play only once in the original comparison also brought the difference close to zero. We can’t recommend a release time from these results.

## Why did seven-yard slants look so good?

Before we matched starting cushion, receivers caught 7 of 11 immediate throws and 5 of 9 later throws. **The matching rule excluded three immediate misses and four later completions.** That left 7 of 8 versus 1 of 5.

![On seven-yard slants the raw catch-rate gap grew from 8 to 68 percentage points when we required a similar starting cushion.](figures/slant-selection.png)

*Figure 11. Fractions show catches over targets against man coverage. We kept a throw if the other timing group had a seven-yard slant with pre-snap cushion within half a yard.*

The immediate group had 0.82 more yards of space at release after weighting. The offense also needed more yards for a first down, averaging 11.75 versus 6.80 before weighting. Only 2 of 8 immediate throws and 1 of 5 later throws reached the marker. Just one possible pair shared both down and distance.

## Does it hold across 6–8 yard slants?

On 28 matched rookie targets, immediate throws gained **3.58 more yards per target**. All six throws recorded in the same frame as the break were caught. Requiring release to follow the break by at least one frame and matching again reduced the difference to **+0.11 yards**.

![The difference in receiving yards per target depends on whether same-frame throws count. None of the intervals excludes zero.](figures/slant-depths.png)

*Figure 12. We matched exact air yards and pre-snap cushion within half a yard. Counts are targets. Lines show 95% intervals from resampling receivers. The first four groups overlap. The final row uses separate plays from returning receivers.*

The [regression using all 39 timed rookie targets](WR_Quick_Throw_Separation.ipynb#Slants-at-six-to-eight-air-yards) estimated **+0.05 yards per target** after adjusting for depth and cushion. We found no reliable reason to favor immediate throws at seven yards or across the wider range.

## Do immediate throws exploit defenders protecting the first-down line?

On 21 rookie slants of 6–8 air yards, both the receiver at release and the pass were short of the marker. We excluded goal-to-go plays. The catch rates were identical before matching, 10 of 14 immediate throws and 5 of 7 later throws.

**Only two pairs matched** on route, exact air yards, exact yards to go and starting cushion within half a yard. Both immediate throws were caught. Only one earned a first down.

![Two pairs of seven-yard slants with ten to go. The one first down came on a same-frame throw. We could identify the defender on only that play.](figures/short-of-marker.png)

*Figure 13. Each row is one throw. Dots show the receiver’s downfield position at release. The diamond shows the only likely man defender we could track. The chart omits lateral distance. A missing diamond means the defender’s position was unknown.*

The first down came on a throw recorded in the same frame as the break. The other pair compared third-and-10 with first-and-10. Neither play converted.

When we [included returning receivers](WR_Quick_Throw_Separation.ipynb#Throws-short-of-the-first-down), immediate throws had **1.18 more yards of space at release** across 14 matched targets. Matching down and excluding same-frame throws left six targets and a difference of 0.48 yards. No pair had defender tracking on both plays, so we can’t tell whether defenders were protecting the marker.

## Can Combine tracking tell us who gets open sooner?

Only 38 targets had enough tracking to follow a likely man defender from the snap. On just **two**, the receiver went from under two yards of space to at least two yards for two straight frames by release. That leaves too few observations to predict when receivers first get free.

We tested a related question on 96 comparable throws released within two seconds. Could we predict who had two yards of space **at release**? On **49 of the 52 targets (94%)** with that much room, the receiver also had at least two yards of cushion before the snap. Cushion measures the primary defender. Separation at release measures the nearest defender. Those two snapshots can’t tell us when the receiver got free.

![Adding speed improved predictions in mixed-year testing and in 2025, but hurt when training on 2023 and testing on 2024. Turn data and nonlinear modeling increased error in all three tests.](figures/early-space.png)

*Figure 14. Each target had a training example from a different receiver on the same route at the same depth. The first row adds speed to the model with traditional tests and NGS grades. Positive values mean lower prediction error. Lines show 95% intervals from resampling receivers. The middle panel reuses 2024 receivers. We had already studied 2025.*

Average and peak drill speeds helped the [ridge regression model](WR_Quick_Throw_Separation.ipynb#Predicting-early-separation) in some tests and hurt when predicting 2024 from 2023. A second model, logistic regression, did pick up a small benefit in that test. By 2025, its error barely changed with speed data (0.1786 to 0.1779), and play context alone did better (0.1592). The nonlinear model lost to the simpler model in all three comparisons. We wouldn’t rank receivers on this evidence.

## Quick throws across three seasons

**We still found no reliable gain in catches or yards.** We compared slants, outs and hitches released 1.6–2.0 seconds after the snap with throws released half a second later.

| Comparison | Quick catch rate | Later catch rate | Quick yards per target | Later yards per target |
|---|---:|---:|---:|---:|
| 429 quick and 338 later targets | 75.84% | 75.11% | 5.62 | 6.05 |
| Both choices simulated on 49 quick targets | 63.89% | 62.18% | 4.92 | 4.66 |

The real throws matched on route, exact air yards, season and career year. Quick throws had **0.95 yards more room at release**. On plays with a recorded starting cushion, the receiver already had **0.90 yards more room at the snap** on average. The two measurements can refer to different defenders.

**What if both passes went to the same receiver?** We kept 46 early and 52 later throws to 20 receivers in 85 games. The release gap grew from 2.90 yards on later throws to 4.42 on early throws. Catch rates were 80.40% early versus 77.41% later. Receiving yards per target averaged 5.84 early versus 6.22 later.

![Matched release gaps, catches and yards per target](figures/receiver-timing.png)

*Each row below the first adds one restriction to the original matches. The 95% intervals for the same receiver exclude zero for separation (+0.56 to +2.47 yards) and include zero for catches (−6.69 to +12.47 percentage points) and yards (−1.69 to +0.86 per target). The same-receiver comparison allows differences in coverage and starting cushion.*

**An earlier replay.** The simulation followed 34 receivers with a tracked defensive back within five yards. Each quick throw had a later comparison on the same route, at the same depth and in the same career year. We allowed matches across seasons. The model simulated both choices on each quick throw.

![Differences in catch probability and yards per target on real and simulated throws. All six intervals include zero.](figures/expanded-timing.png)

*Figure 15. Positive values favor throwing earlier. The lines show the middle 95% of 5,000 receiver resamples for real passes and 200 model refits for simulated passes. The adjusted row uses 712 targets with starting cushion and accounts for coverage, alignment, motion, down, distance and field position.*

**Why we wouldn’t coach from the simulation.** Only 10 of the 49 quick throws had a tracked comparison exactly half a second later. Changing just the release time in the outcome model predicted a gain of 0.31 yards. Changing just the players’ positions predicted a loss of 0.06 yards. When we also kept the same games and defenders out of training, the overall estimate changed from **+0.25 to −0.31 yards**. A simpler model predicted catches and yards slightly better overall on 189 held-out throws.

We gave each receiver equal weight before matching and checked the first 10, 20 and 40 eligible targets separately. None showed a reliable gain. Playing time still limits who we can study. The simulation included 18 of 32 receivers drafted in rounds 1–3 and only 2 of 30 undrafted receivers.

[Read the expanded tests in the notebook](WR_Quick_Throw_Separation.ipynb#Quick-throws-across-three-seasons)

## Does defender movement explain the difference?

We retrained the movement, catch and yards-after-catch models without release timing. For the same 49 quick throws, we compared throwing immediately with waiting half a second.

| Forecast | Catch probability | Receiving yards per target |
|---|---:|---:|
| Throw now | 63.03% | 4.77 |
| Wait while both players move | 63.18% | 4.78 |
| Wait while only the defender moves | 66.07% | 4.93 |

**The small advantage for throwing early disappeared.** Freezing the receiver lets a defender run past the receiver’s old position. That can make waiting look good even when the defender is following the route. On the 48 comparable real throws where the quarterback waited, the gap narrowed on 22.

![The quick-throw advantage falls close to zero after removing timing. The defender estimate depends on whether the receiver moves.](figures/without-release-time.png)

*Figure 16. Positive differences favor throwing now. Lines show the middle 95% of 200 receiver-weighted refits. The last row averages the defender’s contribution with the receiver stationary and moving. Only the extra half-second before release changes. Both players move during ball flight.*

The model attributed **+0.09 yards** to defender movement and **−0.11 yards** to receiver movement. The defender estimate ranged from +0.02 to +0.24 yards in the middle 95% of refits. After accounting for the six comparisons, the wider range included zero (−0.01 to +0.28). The catch difference with the receiver frozen also lost statistical support after this adjustment.

The model predicted defender position about 0.06 yards more accurately than a straight-line forecast. On 189 held-out throws, a simpler model trained on the broader target sample predicted catches and yards about as well. We found no reliable reason to throw earlier based on defender movement alone.

[See the retraining, movement checks and model comparisons](WR_Quick_Throw_Separation.ipynb#Retraining-without-release-timing)

## When does a defender erase the receiver’s gain?

We followed the same defender for the last half-second before 97 later throws to 38 receivers. The gap shrank 53 times. On just seven plays the receiver’s movement added space and the defender closed even more.

**The clearest clue was a defender already moving toward the receiver** in the preceding 0.3 seconds. The defender erased the receiver’s gain on 6 of 23 such plays (26%) and 1 of 74 others (1%). Comparing later throws with and without that clue at the same route, air yards and career year, with cushion within half a yard, left only three pairs. None of those six plays showed the effect.

We then compared quick and later throws. Matching route, air yards and career year left no tracked pairs with identical starting cushion. Allowing a half-yard difference left 11 later throws with a quick comparison. Five gaps shrank. The receiver moved toward the defender on three. That left two examples.

![The defender erased the receiver’s gain on two matched passes.](figures/defender-closing.png)

*Figure 17. Each dot represents a real wait. The shaded region shows plays where the receiver added space and the defender closed more. The two diamonds mark cases with a comparable quick throw.*

| Later throw | WR added | Defender closed | Gap lost | Cushion, later vs quick |
|---|---:|---:|---:|---:|
| 7-yard out | 0.99 yd | 1.90 yd | 0.91 yd | 8.64 vs 8.14 yd |
| 5-yard slant | 2.24 yd | 2.48 yd | 0.24 yd | 2.01 vs 2.50 yd |

Both examples faced man coverage. Both quick comparisons faced zone. Matching coverage left seven later throws and **zero examples**. On the out, the tracked defender started 6.64 yards away, two yards closer than the recorded cushion. Only one tracked pair had release times exactly half a second apart.

![Receiver and defensive back paths over the final half-second on a seven-yard out and a five-yard slant.](figures/defender-paths.png)

*Figure 18. Each point is 0.1 seconds apart. Open markers show the start of the wait and solid markers show release. The dashed lines measure the gap. These are actual plays.*

On seven matched quick throws with an approaching defender, the simulation estimated that throwing now instead of waiting half a second changed catch probability by −1.55 percentage points and receiving yards by −0.12 per target. Both estimates changed sign across refits. **An approaching defender is worth checking on film. We can’t recommend throwing early based on that cue alone.**

[Review the matching and simulation tests](WR_Quick_Throw_Separation.ipynb#Defender-closing-versus-receiver-separation)

## Can we see the passing window closing?

We counted a receiver as open when the nearest tracked defensive back was at least two yards away. We followed that same defender for half a second. Two consecutive readings inside two yards counted as a closure. This measures space around the receiver. We can’t see the entire throwing lane.

We used the last 0.3 seconds of movement to predict where both players would go if they kept moving in a straight line.

| Targets that started open | Closures | Predicted correctly | False alarms |
|---|---:|---:|---:|
| 70 outs, slants and hitches | 8 | 8 | 6 |
| 267 targets across ten route types, including the original 70 | 33 | 31 | 16 |

![Gap forecasts and observed separation on two outs against man coverage](figures/window-warning.png)

*Figure 19. The dotted line marks the decision. Both forecasts crossed below two yards. The actual gap stayed above two yards on the right. These plays illustrate the rule and differ in depth.*

**Does the defender’s movement help?** In the wider sample, adding it reduced prediction error. Only 43 of those 267 targets had another wait with the same route, air yards, man or zone coverage and pre-snap cushion within half a yard. Just one of the 43 closed. We couldn’t verify the improvement in comparable situations. Boosted trees also failed to beat simple regression.

**Should the quarterback throw on the warning?** No matched pair had a warning on both throws with release times half a second apart. Letting the forecast set a different deadline on each play gave four pairs across career years. That’s too few to estimate a change in catches or yards.

We also compared 17 pairs thrown at the **same time** after the snap. Receivers with at least two yards of room averaged 8 percentage points more catches and 1.13 more yards per target. The 95% ranges included losses and gains (−30 to +43 points and −9.20 to +5.77 yards). This comparison measures room at release. It can’t tell us whether throwing earlier would have helped.

[See the timing, matching and receiving results](WR_Quick_Throw_Separation.ipynb#Predicting-a-closing-window)

## Does Combine tracking tell us which WR stays open longer?

We matched different receivers at the same time after the snap, on the same route, air yards and man or zone coverage, with starting cushion within half a yard. Both started open. We followed each defender until the gap stayed below two yards for two frames or the observation ended. No throw appears twice within a test.

| Time observed | Matched pairs | WRs | Pairs with different durations | Correct picks without Combine tracking | Correct picks with Combine tracking |
|---|---:|---:|---:|---:|---:|
| Half a second | 45 | 44 | 9 | 9 of 9 | 9 of 9 |
| One second | 22 | 29 | 15 | 14 of 15 | 14 of 15 |

*Both boosted models used NFL movement, official Combine results and prospect grades. Each comparison held out both receivers. Only pairs with different observed durations have a winner. The two tests can share plays.*

**Could a scout use the Combine alone?** Adding sensor data to the pre-draft model did not improve its predictions. The faster receiver in the Gauntlet stayed open longer in 3 of 9 and 8 of 15 comparisons.

![Change in prediction error after adding Combine tracking at two observation lengths](figures/combine-window.png)

*Figure 20. Each receiver gets equal weight. Points show the change in prediction error for the receiver’s average time open. Lines show 95% intervals from resampling receivers with the predictions held fixed. We chose 20 milliseconds as a research target.*

**Did advanced ML win?** Boosted trees beat standard ridge regression. Once we projected both players’ paths from their current movement, the simple projection was almost as accurate as the full model. On the one-second test the errors were 74.6 and 73.9 milliseconds. Only 11 of the 29 receivers had more than one matched play. The evidence is too thin to rank receivers on this skill.

[Review the Combine features, matched comparisons and model checks](WR_Quick_Throw_Separation.ipynb#Combine-tracking-and-time-open)

## Who stays open longer than expected?

If the WR and defender’s movement predicts 0.5 seconds of space and the WR stays open for 0.8 seconds, the receiver beat the forecast by 0.3 seconds. We tested whether Combine data could predict that difference for receivers the model had never seen.

We kept the same pairs, matching route, air yards, time after the snap, man or zone and starting cushion within half a yard. Each receiver counted equally.

![Predicted and observed extra time for 29 receivers](figures/extra-time.png)

*Figure 21. Each bar shows one receiver’s average time above or below the NFL movement forecast. The dot shows what the Combine model predicted. Only 11 of the 29 receivers had more than one matched throw in this test.*

| Prediction error for each receiver’s average | Half a second | One second |
|---|---:|---:|
| NFL movement alone | 18.68 ms | 75.94 ms |
| Add a Combine correction using ridge regression | 18.50 ms | 76.64 ms |
| Add a Combine correction using nonlinear ML | 18.46 ms | 76.63 ms |

*Lower error is better. Both corrections used official tests, grades and sensors. The nonlinear model chose between boosted trees and kernel regression using training data.*

**Combine tracking didn’t reliably identify who beat the forecast.** On the one-second test, advanced ML picked the right receiver in 4 of 9 pairs where the difference was at least one tracking frame. Ridge regression picked 5 of 9.

[See the tests and uncertainty estimates](WR_Quick_Throw_Separation.ipynb#Time-open-beyond-the-movement-forecast)

## What changes when the pass goes to someone else?

We kept the original targeted pairs. For untargeted WRs, the recorded air yards belong to a teammate. We matched those routes separately using the WR’s depth at the decision, within half a yard. The route, time after the snap and coverage had to match, with starting cushion within half a yard.

| Time observed | Targeted routes | Untargeted routes | WRs | WRs with repeat observations |
|---|---:|---:|---:|---:|
| Half a second | 90 | 1,682 | 77 | 73 |
| One second | 44 | 1,074 | 72 | 68 |

We simulated how each WR and defender might move together, then compared the forecasts with their actual paths. Each route had 512 simulated paths in each of two tests that held out the receiver.

![Simulated gaps and observed movement on two untargeted routes](figures/untargeted-paths.png)

*Figure 22. The shaded area covers the middle 80% of simulated gaps at each instant. A closure needs two consecutive readings below two yards. The corner route crossed the line only on its last reading. The go route closed after 0.7 seconds.*

**The simulation improved the route forecast.** Over one second, prediction error fell from 119.00 milliseconds with ridge regression to 104.29 with simulation. The 14.71 ms improvement fell below our 20 ms research target.

![Errors forecasting individual routes and average time open for each receiver](figures/untargeted-results.png)

*Figure 23. The left chart scores each route. The right chart averages each WR’s results before scoring. All models give each receiver equal weight. Lower bars mean smaller errors.*

**Combine tracking didn’t identify who consistently beat the forecast.** Receiver rankings on alternating sets of routes had a correlation of 0.07. Among 155 pairs where receivers differed by at least 0.1 seconds beyond expectation, advanced ML picked the right WR 73 times (47%). Ridge regression picked 82 (53%).

[See the simulations, matching and receiver tests](WR_Quick_Throw_Separation.ipynb#Including-untargeted-routes)

## Can Combine tracking identify DBs who close the window faster?

We matched 1,056 plays involving 71 defensive backs (DBs). On 1,012 plays the pass went to someone else. We held out each DB, simulated the next second and measured how much earlier or later the gap closed than expected.

![Forecast errors for individual plays and each defensive back’s average time relative to the simulation](figures/db-window.png)

*Figure 24. The left chart uses NFL movement to predict the play. The right chart tests whether Combine data helps predict who beats that forecast. Both ML models use official tests, grades and drill participation. Only one uses measured drill speeds. Lower error is better.*

**The simulation helped predict the play.** Error fell from 104.90 milliseconds with ridge regression to 77.80 with simulation. A stronger comparison, tuned boosted trees, came closer at 86.84 ms.

**The sensors didn’t improve the DB predictions.** Error rose from 37.19 to 37.26 ms. Of 146 matched pairs where the DBs differed by at least a tenth of a second beyond expectation, the model picked the faster DB 83 times without sensor values and 77 times with them.

A WR can also close the gap by running toward the DB. We swapped each player’s path separately to estimate the defender’s part. Tracking still didn’t help. Only 34 DBs had ten matched plays, and the nearest tracked DB could be covering someone else. We wouldn’t use this to rank prospects.

[See the DB simulation, playing-time checks and model comparisons](WR_Quick_Throw_Separation.ipynb#Defensive-backs-and-passing-windows)

## Should the quarterback throw when the gap is about to shrink?

The simulation warned that the receiver would lose room over the next half second on 48 of 70 outs, slants and hitches where the quarterback waited. **The gap shrank on 45 of those 48 plays.** The model missed two other losses of space.

We matched route, exact air yards, man or zone coverage and pre-snap cushion within half a yard. Requiring the same career year and releases exactly half a second apart left one pair. Only the later throw had a warning. **No pair had a warning on both plays.**

![The two 12-yard outs had opposite forecasts. Estimates without defender tracking were too uncertain to recommend either release time.](figures/shrinking-gap.png)

*Figure 25. Left, the observed gap at the earlier decision and the simulated gap half a second later. Right, a separate model using WR movement and play context without DB tracking. Lines show 95% intervals from resampling receivers. Misses count as zero yards.*

The second model agreed with the two-player warning on only 62% of comparable waits. In 20 pairs it flagged, quick throws produced 16 catches versus 17 on later throws. After weighting for receiver participation, quick throws gained 1.30 fewer yards per target. A broader timing comparison favored quick throws by 0.71 yards. Both results were too uncertain to recommend throwing earlier.

[See the forecast, matching and outcome tests](WR_Quick_Throw_Separation.ipynb#Throwing-before-separation-shrinks)

## What if the quarterback waited on those same quick throws?

The model warned that the receiver would lose separation on 41 quick throws to 26 WRs. We replayed each one twice, keeping the same receiver, route, air yards, coverage and starting cushion. We let both players move during the wait and while the ball was in the air.

| Model estimate | Throw now | Wait 0.5 s | Gain from throwing now |
|---|---:|---:|---:|
| Catch probability | 68.25% | 65.63% | +2.62 percentage points |
| Receiving yards per target | 5.13 | 4.94 | +0.19 yards |

![The simulation favored throwing immediately but underestimated the observed quick catch rate by 17 percentage points.](figures/warning-replay.png)

*Figure 26. Left, the estimated gains and the middle 97.5% of 200 refits. Right, predictions for the actual quick throws compared with their recorded outcomes. Each receiver has equal weight. Incomplete passes earn zero yards.*

**The simulation favors throwing now. We still can’t recommend a timing rule.** The model predicted a 68% catch rate on the quick throws. Receivers actually caught 36 of 41, or 85% after weighting. That error is much larger than the estimated benefit. The yardage range included a small loss, and in nearly half the simulated waits the receiver had already run more than a yard past the original target depth by release.

[See the paired simulations, checks against real throws and uncertainty estimates](WR_Quick_Throw_Separation.ipynb#Throw-now-or-wait-on-a-warning)

## Does a better catch model change the result?

We retrained on a pool of 1,968 throws using receiver movement and defender distance at release. On the same 41 quick throws, logistic regression still favored throwing now.

| Estimate | Throw now | Wait 0.5 s | Difference |
|---|---:|---:|---:|
| Catch probability | 75.8% | 64.9% | +10.9 percentage points |
| Receiving yards per target | 5.72 | 4.98 | +0.75 yards |

![The advanced model nearly tied segmented regression. Excluding delayed paths beyond the target reduced the estimated advantage.](figures/catch-replay.png)

*Figure 27. Left, catch prediction error on 125 throws to held-out receivers. Right, the same 32 quick throws before and after excluding delayed paths where the receiver ran more than a yard past the target depth. Each receiver has equal weight. Differences use unrounded estimates.*

All 200 full refits favored throwing now. On the same 32 throws, restricting the paths cut the estimated gain from 0.70 to 0.32 yards per target. The model still underestimated the quick catch rate by 9.4 points. No later throw matched all conditions. **The simulation favors throwing now, but it can’t prove waiting costs yards.**

Boosted trees scored better on the 41 quick throws alone. Across all 86 throws with a warning, segmented regression beat both the trees and the blend. The blend also lost to regression in both season tests.

[See the catch model and simulation checks](WR_Quick_Throw_Separation.ipynb#Retesting-the-catch-model-on-shrinking-windows)

## Can Combine tracking identify who benefits most?

The simulation still favored throwing now on 41 quick throws. Adding each receiver’s Gauntlet and 40-yard dash speeds barely changed who appeared to benefit.

| Model | Catch prediction error on 86 real throws ↓ | Simulated catch advantage | Simulated yards gained per target |
|---|---:|---:|---:|
| NFL-only segmented regression | 0.1631 | +13.56 points | +0.95 |
| Boosted trees with official tests and grades | 0.1667 | +12.53 points | +0.85 |
| Same trees with Combine tracking | 0.1663 | +12.30 points | +0.83 |

![The sensor gains in catch prediction were uncertain. Most receivers’ estimated timing benefits barely changed.](figures/combine-timing.png)

*Figure 28. Left, changes in Brier error with 95% intervals from resampling receivers. Right, each receiver’s change in simulated catch advantage when the boosted model uses his own speeds instead of training averages. The median absolute change was 0.33 percentage points.*

Only 15 receivers had throws at both timings when the window was shrinking. Adding tracking reduced the error in their catch-rate differences by 0.14 percentage points and increased yardage error by 0.03 yards. No pair for the same receiver matched route, air yards, coverage and cushion.

**We can’t reliably rank receivers by who benefits most.** NFL-only regression predicted catches best on the 86 throws with a warning. Tracking improved the trees’ score by 0.0004, below our 0.005 threshold. It helped in the 2024 test and hurt in 2025. The simulation assumes the same pass remains possible after waiting.

[See the receiver comparisons, movement simulations and 100 shuffled-profile tests](WR_Quick_Throw_Separation.ipynb#Can-Combine-tracking-identify-who-benefits-most)

## Do WR route drills tell us who benefits from throwing early?

We replaced peak speed with the time each receiver took to start his turn and his speed entering it. We matched slants and outs to their Combine drills. The Combine has no hitch drill, so we used curls as a proxy and repeated the test without hitches.

![Speed through the turn for three Combine drills and catch prediction error for five models](figures/route-drills.png)

*Figure 29. Left, average speed around the first sustained turn, with equal weight per receiver. Right, prediction error on 86 real throws where the model expected separation to shrink. Lower is better.*

Route drills increased catch prediction error from 0.16635 to 0.17155 in boosted trees. Without hitches, the drills improved the score by 0.0007, short of the 0.005 threshold. The model using official measurements and grades alone did better on that subset.

Only 12 receivers had both release timings on the same route. Switching to drills increased the error in their catch-rate differences by 1.21 percentage points. Yardage error fell by just 0.015 yards per target.

**The simulation still favored throwing now by 0.85 yards per target. We couldn’t reliably identify which receivers benefit most.** In 92 of 100 tests, shuffled drill profiles matched or beat the real profiles.

[See the route matching, model comparisons and simulation checks](WR_Quick_Throw_Separation.ipynb#Can-route-drills-predict-who-gains-from-a-quicker-release)

## Do Combine speed outs predict NFL route execution?

We measured 2,208 regular-season outs by 78 receivers, including 771 targets and 1,437 untargeted routes. We measured cut depth from the line of scrimmage and lateral movement toward the sideline during the next half second.

![Median NFL out route and the change in prediction error after adding Combine speed-out mechanics](figures/out-execution.png)

*Figure 30. Left, the median path across 1,112 rookie outs, aligned at the turn. Right, changes in prediction error on receivers held out of training. Lines show 95% intervals from resampling receivers. The dashed line marks the 0.05-yard improvement threshold.*

| Rookie prediction model | Cut depth error | Lateral error |
|---|---:|---:|
| Ridge regression with scouting data and speed-out mechanics | 3.5580 yd | 0.2991 yd |
| Boosted trees with the same inputs | 3.4845 yd | 0.2791 yd |
| Boosted trees with snap context alone | 3.3768 yd | 0.2797 yd |

**Boosting beat regression on lateral movement. The drill added little.** Adding only the drill to snap context increased both errors. When we retrained on the first ten measurable routes for each of 38 rookies, snap context alone beat the full scouting model on both outcomes. We found no reliable gain from speed outs on either targeted or untargeted routes.

A deeper cut may reflect the play call. The data do not identify the assigned depth, so these estimates cannot grade whether the receiver ran the route correctly.

[See the route measurements, model comparisons and playing-time checks](WR_Quick_Throw_Separation.ipynb#Do-speed-outs-transfer-to-NFL-routes)

## Who moves farther after a comparable cut?

We matched **925 rookie outs by 71 receivers** across different games. Each comparison used the same slot or outside alignment and coverage type. Cut depth and pre-snap cushion each had to be within one yard. We included 296 targets and 629 routes where the pass went elsewhere.

We measured sideways movement in the first half second after the cut. The receiver who moved farther at the Combine also moved farther in **52.2%** of matched NFL comparisons, with an average advantage of **0.002 yards**. The 95% range was 46.3% to 58.1%, giving each receiver equal weight and counting ties as half a win.

On individual comparisons, ridge regression picked the receiver who moved farther 53.7% of the time. Boosted trees reached 61.5% without speed outs and 61.7% with them.

![Combine and NFL movement ranks for 71 receivers and the change in error for the full model](figures/matched-outs.png)

*Figure 31. Each point is one receiver. NFL rank uses his average distance above or below matched peers. On the right, positive values mean the full model made smaller errors. Lines show 95% intervals from resampling receivers. The dashed line marks our 0.05-yard threshold.*

| Model | Average error in a receiver’s difference from peers |
|---|---:|
| Ridge regression with all inputs | 0.1380 yd |
| Boosted trees with all inputs | 0.1260 yd |
| Boosted trees without the speed-out drill | 0.1225 yd |
| Boosted trees with NFL context, official tests and grades | 0.1194 yd |

**Across each receiver’s routes, the drill helped identify two more receivers as above or below their peers, but the distance estimates got worse.** It corrected six calls and spoiled four, going from 47 to 49 correct out of 71. Boosting’s 0.012-yard gain over regression fell short of our threshold.

When we matched targets only with other targets, adding the drill raised error by 0.0075 yards. On untargeted routes it lowered error by 0.0030 yards. Neither result supports using the drill to rank receivers.

[See the matching, model tests and playing-time checks](WR_Quick_Throw_Separation.ipynb#Which-receivers-move-farther-after-comparable-cuts)

## Who keeps speed through the cut and accelerates out?

We used the same alignment, coverage, depth and cushion matches. We required an approach speed of at least 2 yards per second because a very slow start can inflate the percentage of speed retained. That left **869 rookie outs by 71 receivers**, including 281 targets and 588 untargeted routes.

We compared each receiver’s speed at the turn with his approach speed, then measured how much speed he gained or lost over the next half second. The better Combine result picked the receiver who retained more speed **50.3%** of the time and the one who accelerated faster **51.5%** of the time.

![Speed before and after the turn and changes in receiver prediction error](figures/out-speed.png)

*Figure 32. Left, average speed around the turn, with equal weight per receiver in each group. Right, the full boosted model’s improvement over three alternatives. Lines show 95% intervals from resampling receivers. The dashed lines mark our minimum useful gains.*

| Model | Retention error in percentage points | Acceleration error in yd/s² |
|---|---:|---:|
| Ridge regression with NFL context and movement only | 1.651 | 0.378 |
| Ridge regression with all inputs | 1.956 | 0.483 |
| Boosted trees without the speed-out drill | 1.787 | 0.431 |
| Boosted trees with all inputs | 1.853 | 0.438 |

Each error measures how far the model missed a receiver’s average difference from comparable peers. Both receivers in every comparison stayed out of training.

**The simpler NFL-only regression beat the full boosted model on both measures.** Boosting improved on regression when both used every input, but adding the speed-out drill made the trees less accurate. The drill’s acceleration measurement also varied considerably between attempts.

The clearest difference came from knowing how fast the receiver entered the NFL cut. Removing approach speed and its recent change raised the NFL regression’s retention error from 1.65 to 3.91 points. When we required entry speeds within 0.5 yd/s, the drill still offered no reliable improvement across 651 routes.

We refit the models 200 times per outcome, changing how much each receiver counted. Adding the drill never reached our minimum improvement of 0.4 percentage points for retention or 0.04 yd/s² for acceleration.

[See the speed measurements, repeated attempts, model comparisons and playing-time checks](WR_Quick_Throw_Separation.ipynb#Who-keeps-speed-through-the-cut-and-accelerates-out)

## Who approaches NFL cuts faster?

We averaged speed from 0.5 to 0.3 seconds before the turn. This time we kept slow approaches because speed itself was the outcome. We compared **925 rookie outs from 71 receivers**, including 296 targets and 629 untargeted routes. Each pair matched on alignment and coverage type, with cut depth and pre-snap cushion each within one yard.

The faster receiver in the Combine drill also approached the NFL cut faster **50.6% of the time**. The 95% range was 45.4% to 55.8%. Each receiver counted equally.

![Approach speeds by cut depth and the changes in prediction error from boosting and adding the Combine drill](figures/out-approach.png)

*Figure 33. Left, median speed and the middle 80% of routes at each depth. Right, changes in prediction error for unseen receivers. Positive values mean lower error. Lines show 95% intervals and the dashed line marks the 0.02 yd/s threshold.*

| Model | Error in average speed relative to peers |
|---|---:|
| Ridge regression with NFL context, official tests and grades | 0.3818 yd/s |
| Boosted trees with NFL context and the speed-out drill alone | 0.3810 yd/s |
| Boosted trees with NFL context, scouting data and peak speeds | 0.3875 yd/s |
| Same trees with the speed-out drill added | 0.3907 yd/s |
| Ridge regression with all inputs | 0.4059 yd/s |

**Deeper cuts were faster. The drill didn’t reliably tell us which receiver would be faster at the same depth.** The lowest error came from boosted trees using context and the drill alone. Their advantage over regression with official tests and grades was less than 0.001 yd/s and reversed in 2025.

We also swapped drill results between similar receivers and retrained the models. The shuffled results matched or beat the real ones in 9 of 100 runs for the lowest-error model and 50 of 100 for the full model.

To check playing time, we took the first ten matched outs for each of the 36 receivers who had that many, then matched them again within this group. Adding the drill to the trees with scouting data and peak speeds reduced error by just 0.0002 yd/s.

[See the matched comparisons, model tests and playing-time checks](WR_Quick_Throw_Separation.ipynb#Who-approaches-NFL-cuts-faster)

## Does the speed out predict separation gained after a cut?

We picked the closest tracked defensive back at the turn and measured how the gap to that same player changed over the next half second. Of 1,081 rookie outs, 151 had a tracked DB within five yards at the turn. We matched slot or outside alignment and exact coverage, allowing differences of up to 0.5 yd/s in approach speed and one yard each in cut depth and pre-snap cushion.

That left **33 routes from 22 WRs**. The gap grew on 13 routes and shrank on 20. The closest tracked DB could be covering another receiver. On four of the 13 gains, the WR’s own movement actually brought him closer to the defender.

Across 22 distinct pairs, the WR who moved farther sideways in the Combine drill gained more separation 10 times, with one drill tie. Simply projecting each player’s last 0.3 seconds of movement forward picked the right WR **20 times**. Some routes appear in several pairs.

![Actual separation gains compared with a movement projection, and error reductions from the best model](figures/out-separation.png)

*Figure 34. Each dot on the left represents a route. On the right, positive values mean lower prediction error for unseen receivers. Lines show 95% intervals. The dashed line marks the minimum useful improvement of 0.05 yards.*

We scored each forecast on how closely it predicted a receiver’s average gain relative to his matched peers. Lower error is better.

| Forecast | Average error across WRs |
|---|---:|
| Project both players forward | 0.3180 yd |
| Correct that projection with ridge regression and all inputs | 0.3365 yd |
| Correct it with Gaussian kernel regression without speed outs | 0.3373 yd |
| Same Gaussian model with speed outs | 0.3171 yd |

**The best model barely beat the simple projection.** The drill helped that model by 0.0202 yards, but its advantage over the projection was only 0.0009 yards. Adding the drill increased error when we included returning receivers.

Fifteen of 22 rookies had just one matched route. We gave each WR equal weight, but there is too little evidence to rank prospects on this result.

[See the defender checks, model comparisons and sensitivity tests](WR_Quick_Throw_Separation.ipynb#Does-the-speed-out-predict-separation-gained-after-a-cut)

## When will the passing window close?

At 1.5 seconds after the snap, could we predict when a WR’s separation would first fall below two yards? We followed the nearest tracked DB at that moment, starting two to five yards away, until the throw or one second later. Two readings in a row below two yards counted as a closure. The deadline was the last frame before those readings.

Of 826 rookie routes, 505 had a full second to observe. The QB targeted the receiver on 85 and threw elsewhere on 420. On shorter plays we stopped measuring at release. We held out entire receivers and shared plays and gave each of the 65 WRs in the main test equal weight. All three seasons had already been studied.

![Two real corner routes show an accurate forecast on the left and a late one on the right](figures/deadline-examples.png)

*Figure 35. The circle marks the last open frame. The dotted line marks the NFL-only simulation’s forecast. The receiver on the left got open again. On the right the predicted deadline came 0.2 seconds too late.*

**The NFL-only simulation had the lowest timing error.** It beat the straight-line projection by 22 ms and a simple regression using that projection by 13 ms. Our minimum useful improvement was 20 ms against the strongest simpler alternative.

![Timing errors and the effect of adding tracking to the same model](figures/deadline-models.png)

*Figure 36. Left, lower timing error is better. Right, the change from adding Combine tracking to models that already knew the official results and prospect grades. The lines show 95% intervals from resampling receivers.*

Adding Combine tracking increased error by 0.26 ms in the simulation and 0.21 ms in boosted trees. The simulation's 95% interval ranged from 1.57 ms worse to 1.21 ms better. Neither model showed a reliable benefit from drill data.

**Could a QB act on the warning?** Of 190 actual closures, the NFL-only simulation predicted a deadline on time in 109 (57%), predicted one too late in 43 and missed 38. Only 84 calls gave at least 0.1 seconds of advance notice. The straight-line projection made more timely calls (119) but also more false alarms (33 versus 27).

No real target pair matched the predicted deadline, route, air yards, coverage and starting cushion with one throw on each side of that deadline. We can use this to select film for review. We can’t establish that throwing before the gap closes improves catches or yards.

[See the forecasts, simulations, matching and playing-time checks](WR_Quick_Throw_Separation.ipynb#When-will-the-passing-window-close)

## Can a WR reopen the passing window?

The earlier 33 of 158 counted **routes**, with different amounts of time left to get open. Following each loss for half a second, including some beyond the original cutoff, gave 30 reopenings in 174 routes.

We then looked for the first loss of separation between 1.3 and 3 seconds after the snap. We started the clock after two readings inside two yards of the same tracked DB. A return to at least two yards for two consecutive readings counted as a reopening. We stopped at release.

| Rookie routes with a full half second | Reopened | Rate |
|---|---:|---:|
| Targeted | 11 of 62 | 17.7% |
| Untargeted | 60 of 331 | 18.1% |
| All | 71 of 393 | 18.1% |

![Two crossing routes that reopened, one anticipated by the straight-line forecast and one missed](figures/reopen-examples.png)

*Figure 37. The dotted vertical line marks the forecast. Orange shows where the gap would go if both players kept moving straight. The circle marks the second open reading.*

**Much of the answer was visible in the play.** Continuing both players' movement in a straight line predicted 57 of 71 reopenings, with five false alarms. The defender's movement accounted for more of the widening gap on 29 of 71. Other defenders may be missing from the tracking.

![Receiver forecast errors and how much adding Combine sensors helped](figures/reopen-models.png)

*Figure 38. Left, lower error means a better estimate of each WR's reopening rate. Right, the gain from adding Combine sensor measurements after official tests and grades. The horizontal lines on the right show 95% intervals from resampling receivers.*

**Combine tracking didn't reliably identify which WRs would get open again.** It improved the boosted model's error by 0.0011, below our 0.005 threshold. It hurt in both year-to-year tests. Boosting had the lowest average squared error for WR rates, but its advantage over simple regression was too small to qualify.

We gave each of the 63 receivers equal weight. Only 19 had ten opportunities. Among 36 with observations in consecutive seasons, higher rookie rates didn't carry over consistently. This can help pick plays for film review. We wouldn't use it to rank prospects or tell a QB to wait.

[See the models, simulation and playing-time checks](WR_Quick_Throw_Separation.ipynb#Can-a-WR-reopen-the-passing-window)

## Do Combine mechanics improve the predicted WR path?

We paused each play 1.5 seconds after the snap and predicted the next second of the WR’s route. Each forecast used 32 possible paths from other receivers with similar movement. We tested whether a WR’s Combine mechanics could improve the expected path or tell us which paths to trust.

![Two out routes where personalization helped on the left and hurt on the right](figures/wr-path-examples.png)

*Figure 39. Each route starts at the WR’s location when the forecast begins. Gray lines are simulated paths. The arrows in the error labels show the change from NFL movement alone to the model with scouting data. These examples illustrate opposite outcomes.*

**The model using only NFL movement and game context gave the most accurate forecasts.** We measured the average distance between the predicted and actual positions at ten instants. Every receiver counted equally.

| Forecast | Targeted | Untargeted |
|---|---:|---:|
| Linear regression with NFL movement | 0.3303 yd | 0.3068 yd |
| Nonlinear model with NFL movement | **0.3182 yd** | **0.2963 yd** |
| Add official tests and grades | 0.3205 yd | 0.2977 yd |
| Add sensor measurements | 0.3263 yd | 0.3017 yd |
| Also favor paths from similar prospects | 0.3290 yd | 0.3058 yd |

![WR trajectory errors on targeted and untargeted routes](figures/wr-path-models.png)

*Figure 40. The sample includes 8,806 routes by 79 rookies. Each test held out the receiver and any shared plays. We only scored routes where the QB held the ball through 2.5 seconds. The model never saw who got the pass.*

**Where did ML help?** The nonlinear NFL model improved the score for the range of possible paths by 2.4% over linear regression. A simpler regression with squared terms and interactions narrowed that gain to 0.6%. The average position gain over linear regression was 0.011 yards, below our 0.05-yard threshold.

Adding Combine sensors on top of tests and grades reduced average error for 14 of 79 WRs. None improved by 0.05 yards across all their routes. Overall, adding sensors also increased error when we trained and tested on exactly the first 10, 20 or 40 eligible routes per WR. The sample favors players who got on the field. All 32 early-round WRs qualified, compared with 9 of 30 undrafted WRs.

Including untargeted routes helped predict actual targets by about 0.01 yards. These forecasts describe routes while the QB held the ball. They cannot tell us what would have happened after delaying a quick throw.

[See the path simulations, full speed-out comparison and validation](WR_Quick_Throw_Separation.ipynb#Do-Combine-mechanics-improve-the-predicted-WR-path)

## WR separation above expectation

Can a receiver consistently create more room than we expect? We adapted the [SLIME method from Ghostbusters](https://github.com/lucca-ferraz/nflbigdatabowl2026/blob/main/code/catch_prob_over_cde.R) to measure separation in yards.

We picked the nearest tracked defensive back within five yards at 1.5 seconds after the snap. At 2 seconds, we compared the actual gap with the average gap to simulated defenders. On the first hitch below, the WR had 3.03 yards of space. The model expected 2.58. His route scored **+0.45 yards**.

![On two hitches against man coverage, the receiver had 0.45 yards more space than expected on one and 0.33 less on the other.](figures/sae-examples.png)

*Figure 41. Both replays keep the real WR path. Hollow markers show starting positions. Gray dots show possible defender positions at 2 seconds. These examples illustrate the calculation. The closest tracked defender may have a different assignment.*

**Did the score carry over?** We tested 1,277 rookie routes from 73 WRs, including 238 targets and 1,039 routes where the pass went elsewhere. The defender replay scores had almost no correlation between the first and second halves of the season (0.01). Adding the early replay score to a later forecast reduced error by just 0.00025 yards.

We also tried predicting both players from their movement at 1.5 seconds. We estimated separate receiver and defender effects and gave less weight to a WR’s early score when he had few routes.

![Change in later separation error from the early receiver score, nonlinear model and Combine tracking. Every estimate falls below the required 0.05-yard improvement.](figures/sae-models.png)

*Figure 42. Each of 50 WRs counted equally. We used weeks 1–9 to score them and 717 later routes to test them. The sensor comparison adds dash, Gauntlet and speed-out tracking to official tests and grades. The intervals resample receivers. The dashed line marks our minimum useful gain.*

**Advanced ML didn’t beat simple regression.** Error in each WR’s average later separation was 0.0683 yards with the nonlinear model and 0.0682 with ridge regression. Removing the Combine sensors improved the nonlinear model to 0.0644. On targets alone, sensors helped by 0.0072 yards, but the 95% interval ran from −0.0104 to +0.0267.

**Playing time matters.** Only 3 of 30 undrafted WRs appeared in both periods, compared with 25 of 32 early picks. Adjusting for who played and checking the first 10, 20 and 40 routes did not establish a useful gain. We’d use the replay to pick plays for film review. The evidence is too weak to rank receivers or tell a QB when to throw.

[See the simulations, WR scores and validation](WR_Quick_Throw_Separation.ipynb#WR-separation-above-expectation)

## Does throwing earlier help the offense?

**Archived studies.** These analyses have different targets or outcomes. They do not contribute to the same-receiver replay. [Original team study design](QUICK_THROW_PLAN.md) · [Return to the receiver results](#does-a-better-catch-model-change-the-result)

**Earlier passes were completed more often. We found no reliable gain in net yards.** We started with 14,691 plays where a rookie WR was on the field and the QB still had the ball 1.5 seconds after the snap. We compared releases half a second apart at five points in the play.

This time the QB could throw to anyone. A sack or scramble during the wait counted. The earlier study of the same routes and air yards answers a narrower question.

| Weighted comparison | Earlier release | Half a second later |
|---|---:|---:|
| Completions per 100 decisions | 73.9 | 62.9 |
| Average pass depth | 3.6 yd | 6.5 yd |
| Net yards per completed play | 7.5 | 9.8 |
| Net yards per decision, including failures | 5.55 | 6.14 |

The shorter passes help explain the trade-off. One delayed play carried 20% of the weight at one clock. Limiting those weights reduced the completion difference from 11.0 to 8.2 percentage points. Giving every WR equal weight changed the yardage difference from −0.59 to +0.27. We cannot tell how much of the completion difference comes from timing versus the openings the QB saw.

![Five methods associate earlier releases with more completions and lower net yardage.](figures/timing-team.png)

*Figure 43. Differences favor earlier throws when positive. Lines on the first two rows show 99.17% resampling ranges with the models held fixed. The other rows give separate model estimates. Unequal starting conditions remain after weighting.*

### What if the window is shrinking?

![Among warnings, 62.1% ended with a smaller gap that still measured at least two yards.](figures/timing-warning.png)

*Figure 44. On 850 plays the QB waited long enough to check 2,568 warnings. A play can contribute more than one warning. We followed the same tracked defender for half a second. Two yards is a reference distance. It cannot tell us whether a pass would be safe.*

**The gap shrank after 94.3% of warnings, but it fell below two yards after only 32.2%.** A straight-line projection was already right on 93.5% of its warnings. The gap can shrink because either player moves, and the WR may still have room.

We found 77 immediate and 163 delayed passes after warnings. Only 21 receivers appeared at both timings at a common clock. Just three were targeted at both. The estimated yardage difference was compatible with a loss of 2.4 yards or a gain of 2.3. We couldn't establish that a warning makes an early throw more valuable.

A separate model doubled the odds of throwing early only during warnings. Across **all** eligible plays it estimated 0.10 more completions per 100 plays and essentially unchanged yardage. That average includes thousands of plays where the rule never acted.

Why did the [earlier simulation](#does-a-better-catch-model-change-the-result) favor throwing now by 0.75 yards? It replayed 41 selected quick targets and kept the same WR and pass depth. Here we let the QB switch targets and counted how the entire play ended. We still lack enough comparable throws to confirm the earlier estimate for those receivers.

The advanced models missed our minimum improvements on 5,351 observed throws. Adding Combine tracking to the model with grades changed yardage error by less than 0.001 yards. We would use the warning for film review. The evidence doesn't support an automatic throw instruction or a receiver ranking.

[See the timing tests, playing-time checks and model comparisons](WR_Quick_Throw_Separation.ipynb#Testing-the-release-decision)

## Do earlier throws cause more completions?

We compared **5,351 actual passes** in 581 games. A throw at 1.8 seconds was compared with one at 2.3 seconds using movement through 1.7 seconds for both. The earlier group completed **72.7% versus 64.7%** after adjustment. Giving each tracked WR with both timings equal weight reduced the difference to 5.9 points, with enough uncertainty to include no gain.

After balancing the recorded conditions, early throws traveled **3.7 air yards** on average, versus **6.8** for later throws. We kept the **5,045 passes** with distances seen at both timings after balancing. On those plays the gap was 5.27 points. Giving the groups the same mix of short and long throws brought the rates to **69.47% early and 69.45% later**.

![The early completion gap falls from 5.27 points to 0.02 points after balancing pass distance.](figures/completions-depth.png)

*Figure 45. Each row compares the same 5,045 passes. Lines show descriptive 95% resampling ranges by receiver and game. After matching air yards within each clock pair, the difference ranged from −3.47 to +3.49 percentage points.*

**The QB might throw early because an easy pass is already available.** Throwing early might also make that short pass possible. Matching distance helps explain the numbers, but it cannot tell us which happened. The previous team study also counts plays where waiting could end in a sack or scramble.

### What did we simulate?

| Test | Model | What it answers |
|---|---|---|
| Replay 41 quick targets with shrinking windows | Conditional density forests for movement and ball flight, then a catch model | The logistic model favored throwing now by 10.9 points if the QB kept the same receiver and pass depth. |
| Let the QB change targets across 14,691 plays | Separate forests for throwing and waiting | The model estimated 9.9 points more completions and 0.67 fewer net yards per play for earlier releases. |
| Test whether timing has to be the cause | Two Monte Carlo simulations of one million plays each | Both reproduced about an eight-point gap by design. In one, timing helped. In the other, the QB chose easier openings early and timing had zero effect. |

**Could ML identify a timing advantage?** Across all 5,351 passes, boosted trees lowered completion prediction error from 0.21321 to 0.21134 versus logistic regression. The improvement fell short of 0.005. A different predicted timing benefit for each situation scored worse than applying the same average gap everywhere.

**What could we predict about a catch?** On 1,072 passes to the selected receiver with release timing known, trees beat simple regression by 0.0071 Brier points. That result missed our statistical standard after checking multiple models. Adding Combine tracking did not reliably help.

Later, we hid release timing and [froze every play at 1.5 seconds](WR_Quick_Throw_Separation.ipynb#Predicting-a-catch-before-release). Trees lowered error by 3.51% versus regression. This follow-up measured how predictable the result was on a pass to that receiver. It supplied no estimate of what waiting would change.

[Methods, simulations and full results](WR_Quick_Throw_Separation.ipynb#Do-earlier-passes-cause-more-completions)

## Is five yards a reason to throw early?

Five-yard passes made up **16.6% of early throws and 11.1% of later throws**. Longer throws also differed. Only 6.1% of early passes traveled more than ten air yards, versus 24.4% of later passes.

![Early passes more often traveled five yards. Completion rates at that distance were 78.8% early and 73.6% later.](figures/five-yard-passes.png)

*Figure 46. Left, each point uses all 1,962 early or 3,389 later attempts as its denominator. Only depths from 0 to 12 are shown. Right, catches on the 700 passes that traveled exactly five yards. Early means 1.6–2.0 seconds after the snap and later means 2.1–2.5.*

**Did the early throws work better?** At five air yards, the observed difference was +5.2 completion points. The 95% range ran from −1.0 to +11.1 points. Comparing similar plays still left room for either a loss or a gain.

**Where was the receiver?** On 108 completed five-yard passes to the tracked WR with arrival data, his median depth was 2.22 yards at 1.5 seconds, 3.97 at release and 5.02 at arrival.

**Could a QB use this on the field?** We found 1,832 plays with a tracked rookie WR 4–6 yards downfield at 1.5 seconds. A model that encouraged earlier releases estimated 2.16 more team completions per 100 plays and 0.02 extra yards per play. The same change estimated 2.38 more completions elsewhere. Five yards did not stand out as a reason to speed up the throw.

[See the timing comparisons and uncertainty checks](WR_Quick_Throw_Separation.ipynb#Is-five-yards-a-reason-to-throw-early)
