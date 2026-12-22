# Do quick throws improve catches and yards?

**Archived team study.** This design allowed the quarterback to switch receivers. See the [current proposal](MODEL_REVIEW.md) for the comparison that keeps the intended receiver fixed.

**Decision for a coach** — When a receiver has space and the defender is closing, should the QB release now or let the play develop for another half second?

**Study status** — The [timing study](WR_Quick_Throw_Separation.ipynb#Testing-the-release-decision) ran on the supplied regular-season data. The text below preserves the original design. The overall comparison passed the receiver counts and retained important imbalances. The warning subgroup failed the receiver-count screen. All seasons were previously explored. A randomized practice experiment remains outside the available data.

## What we know

On comparable targets the WR had 0.77 more yards of separation at release on quick throws. The quarterback could have seen that opening and acted on it. Changing his release time cannot change the space the WR already had at the snap.

The strongest reason to pursue this idea is that on **45 of 48** real waits flagged by the earlier model the gap did shrink. The model predicted any loss of space. A WR can lose a foot and still be wide open.

On 41 flagged quick targets the revised simulation favored throwing immediately by **10.9 percentage points in catches and 0.75 receiving yards per target**. All 200 refits favored throwing now. But there were no fully matched pairs with warnings on both plays. In the same 32-play subset, ruling out delayed paths too far beyond the original target depth reduced the gain from 0.70 to 0.32 yards. The quick catch forecast missed the actual rate by 9.4 points. A common prediction error could cancel between choices. The error on the unobserved choice is unknown.

## Claims to test separately

| Question | Comparison | Evidence needed |
|---|---|---|
| Does releasing earlier help the offense on average? | Same decision time, release at the next frame versus five frames later, allowing the target to change | More completions and more net yards per eligible play, with separate estimates for each |
| Does it help specifically when the receiver is losing room? | Estimate that timing difference in plays with and without a warning | A positive effect under warnings and a positive difference between the two effects |
| Does that receiver benefit? | Select a WR before the action. Follow his catches and yards even if someone else gets the pass | Adequate timing overlap and stable results for the preselected WR. For a forced throw to him, use the separate practice experiment |
| Do quick throws always win? | Look for situations where waiting is better, including stable or widening gaps | A credible reversal contradicts the universal claim. Even favorable results in every measured group support only those groups |

**Example.** A QB waits, loses the original WR, then finds the TE for 12 yards. Record a completion and 12 team yards, zero catches and zero receiving yards for the original WR. If the QB takes a seven-yard sack, record no completion and −7 team yards. Both outcomes belong in the coaching comparison.

## 1. Establish which comparisons are possible

Use only the supplied 2023–25 regular seasons. Use rookie WRs for the main analysis. Include returning players separately, keeping each player’s seasons together. Rebuild from player participation, schedule, Combine roster and game tracking. The old target table omits sacks, scrambles and many alternative reads.

Choose a WR aligned outside or in the slot, with the lowest eligible player ID as a reproducible tie-breaker. Never use the eventual target to make that choice. For the defender study, first require a qualifying gap to the closest tracked opposing DB. Repeat with one WR chosen by a fixed random seed and with all eligible WRs sharing one play’s weight. A tracked DB can be covering someone else.

The screen identified **28,654 distinct plays** across career years before clock checks. Team pass outcome and net yards are consistent across rows on all of them. Zero plays have a participant aligned at QB. Only 7,103 plays have a recorded target among supplied participants. An unobserved target may have been a teammate outside the dataset.

| Rookie WR plays still live at 1.5 s | Plays | Pass at 1.6–2.0 s | Later pass | Sack | Scramble |
|---|---:|---:|---:|---:|---:|
| All visible rookie WR plays | 14,691 | 1,962 | 10,894 | 1,026 | 809 |
| Tracked DB within 5 yd | 1,590 | 229 | 1,174 | 104 | 83 |
| Tracked DB 2–5 yd away | 912 | 131 | 671 | 59 | 51 |

These are opportunity counts. They do not compare outcomes. Of 15,395 rookie plays before filtering, 191 had ambiguous or missing event timing, 498 had an event at or before 1.5 seconds and 15 lacked a WR position at that instant. The broad screen includes a pass to anyone. Only 24 of the 131 early passes in the last row went to the preselected WR.

**Check the exact half-second comparison.** At 1.5, 1.6, 1.7, 1.8 and 1.9 seconds, take each play still live. Compare releases 0.1 and 0.6 seconds later at the same landmark. A play may enter several risk sets. It contributes only one observed release to this count.

| Across the five clocks | Distinct plays | Releases now / delayed | Same WR present at both timings at a common clock | Same WR targeted at both |
|---|---:|---:|---:|---:|
| All rookie WR plays | 14,691 | 1,962 / 3,389 | 70 | 51 |
| Rookie with DB 2–5 yd away | 1,332 | 127 / 255 | 33 | 5 |
| All career years with DB 2–5 yd away | 3,086 | 313 / 540 | 48 | 14 |

These counts precede the warning, route and coverage restrictions. The last column fails the 30-WR screen even after including returning players. **Stop the same-WR, forced-target comparison at descriptive results.** The team question remains worth testing. The warning subgroup may also run out of comparable decisions.

## 2. Define the decision before fitting models

Follow the [target trial framework](https://www.bmj.com/content/378/bmj-2022-071108.full). Freeze this specification, data version, source revision, margins, feature list, split assignments and seeds before comparing the new outcomes.

1. **Start at the same clock.** Use the five landmarks above. Require one snap, a live pass play and a WR visible at that time. Each timestamp is a separate opportunity, with the main estimate averaging the five clock-specific effects equally. Report the single 1.5-second start and first eligible landmark separately. Cluster all appearances of the play. Never select the start by subtracting time from the eventual throw.
2. **Define two strategies.** At 1.7 seconds, for example, the immediate rule attempts a pass at 1.8. The delay rule holds through 2.2 and attempts a pass at 2.3. The QB may choose any receiver or throw away. A sack, scramble or loss of possession before the prescribed release ends the decision and counts toward that strategy. Use the observed mix of targets and depths conditional on history at each release. The 10 Hz data give release frames. The instant the QB decided is unknown. Repeat with features lagged by another 0.1 and 0.2 seconds.
3. **Preserve the sequence.** Use snap, forward-pass, sack, strip-sack and run events. Inspect conflicting tags, fumbles, handoffs and missing frames by team, year and outcome. Check run timing against alternative definitions. Vary ambiguous event order and exclusions. Retain early sacks and scrambles in every compatible strategy. Never classify a sack before the release opportunity as a voluntary decision to wait. The roster captures recorded, non-nullified pass plays and cannot represent every designed dropback.
4. **Use available information.** Include score, clock, down, yards to go, field location, formation, alignment, motion, cushion, season, offense, defense, observed WR/DB position, velocity, acceleration, depth and gap trend. Include only verifiable pressure events already recorded by that instant and mark missing coverage. Treat missing pass rushers as unknown. Keep realized target, final air yards, final route and coverage labels, pressure summaries, release gap and pass result out of the decision features. For the older same-route and same-depth question, retain the matched replay as a separate diagnostic. Use intended routes or coverage in the main design only if known before the decision.
5. **Freeze the warning.** Within the 2–5 yard subset, predict the mean gap to the same DB after 0.5 seconds if the ball stays in hand. Use only preceding movement and train on other players’ observed waits, including untargeted routes. Flag a decline from the current gap. Validate on real waits against straight-line projection, including calibration by initial gap. Check a decline of at least 0.5 yards and crossing below two yards separately. Score the warning before either timing choice. A QB’s decision to wait can itself select the observable training examples. Refit using inverse probabilities of observing an uninterrupted half second, check the weight distribution and compare with the unweighted warning.

## 3. Estimate the advantage and try to disprove it

**Primary outcomes.** Calculate team completions per 100 eligible decisions and net team yards per eligible decision, counting interceptions and failed attempts as no completion and retaining the official yards. Report sacks, interceptions, turnovers where observable, first downs and expected points added separately. For the selected WR, report target rate, catches and receiving yards per opportunity. Confirm recorded catches and yardage, flag unknown outcomes and keep catches with negative yardage. Yards after catch among completed throws is a selected subset.

**Estimator.** Make a row for each live tenth of a second. Create two copies of each eligible play at its landmark, one per rule. Stop following a copy when observed release timing deviates from its rule. After a compatible release, follow the play through its outcome. Retain competing outcomes while the rule is followed. For example, a pass at 2.0 is incompatible with both exact rules in the 1.7 example, but its earlier frames inform the chance of continuing to hold. Estimate those chances at every step using only the history available then. Within each frame, model a competing exit first, then release versus continued possession among plays still live. Check the reverse ordering for ambiguous timestamps. Weight surviving copies by the inverse product of their probabilities of following the rule. Compare with a longitudinal outcome model that works backward through the same decisions. See [Hernán and Robins on sustained strategies](https://www.hsph.harvard.edu/miguel-hernan/wp-content/uploads/sites/1268/2024/01/hernanrobins_WhatIf_2jan24.pdf#page=184).

**Overlap comes first.** Before reporting effects, publish both action counts, distinct WRs, games, probability distributions, largest weights, and effective sample size from squared total weight divided by the sum of squared weights. Check weighted balance at the landmark and each risk set against its eligible history. Flag standardized differences above 0.10. Require at least 30 distinct WRs represented at both timings and ten per class for a recommendation. Apply this again within the warning group. Investigate any failure, including estimates driven by a handful of weights. Report untrimmed and capped weights and the population lost under restrictions. With unsupported choices, give counts and uncertainty limits only.

**A separate policy question.** Separately estimate what might happen if the odds of releasing were doubled at each live frame from 1.6 through 2.0 seconds, compared with usual behavior. A 20% chance would become 33.3%. Keep later decisions natural. Follow [Kennedy’s incremental intervention method](https://doi.org/10.1080/01621459.2017.1422737). This asks about encouraging earlier throws and cannot establish the effect of an exact 0.5-second delay.

**Playing time and uncertainty.** Use one contribution per play within each clock for the team estimate. Also standardize to equal receiver weight and separately compare each WR’s first 10, 20 and 40 eligible plays versus increasing minimum samples. Report draft-round participation, preseason exclusions, tracking availability and the effect of including later seasons. Avoid treating unobserved opportunities as failures. Group by WR, remove shared plays from training and repeat excluding shared games and DBs. Use 5,000 cluster resamples with separate game and receiver checks, at least 200 full refits and leave-one-receiver, team and game influence checks. Keep a repeated play together at all clocks. Retain both favorable and unfavorable results.

**Falsification.** Test for apparent timing effects on a held-back predecision measure such as a past gap change. Check that editing post-landmark outcomes cannot alter earlier features. Simulate a known zero timing effect with realistic throw selection and verify recovery. Quantify how strongly an unmeasured open second read or pressure imbalance would have to affect outcomes to erase the estimate. For example, a 10-percentage-point imbalance in a factor worth 2.5 yards can account for 0.25 yards under a simple additive model. Missing QB reads, incomplete tracking and play design can still confound the result. State this limitation even if all checks pass.

## 4. Separate football value from model performance

| Test | How to decide |
|---|---|
| Earlier release helps on average | Compare both primary outcomes overall. A gain in completions alone supports only that endpoint. Report the trade-off if yardage or turnovers worsen. |
| A shrinking gap changes the decision | Estimate the early-minus-delay gain within each warning group. Test the difference between those gains directly. Compare the policy of accelerating only under a warning against accelerating on every eligible play and usual timing on held-out plays with support. |
| Waiting sometimes helps | Report predeclared strata by initial gap trend, slot versus outside and short versus long distance to go. Use a separate adjusted family for exploratory interactions. Sparse groups remain unresolved. |
| Advanced ML adds value | Compare regularized logistic and spline models for probabilities and ridge for yards against boosted trees and a conditional density forest simulation. Score observed choices in both timing arms using Brier score, log loss, calibration and absolute yardage error. A larger simulated timing effect earns no credit. |
| Combine tracking adds value | On identical WRs and clocks, compare NFL-only, official measurements, grades, simple speeds, then repeatable speed-out mechanics. Remove sensors and run 100 whole-profile shuffles within class and drill availability. Require gains against the strongest simple model and the same advanced model without sensors. |

Use two repetitions of five receiver folds and three inner folds. Fit preprocessing, warning models, action probabilities, calibration and tuning inside training data. Test 2023 to 2024 and earlier years to 2025 as retrospective transfers. The original simulation remains a benchmark. For the new replay, let the destination, target, flight and possible end of the play change. Show how results depend on the assumed behavior of untracked players. Check observed movement on waits, catches and yardage in each arm, and predicted versus observed risk of exit. Repeated simulations never increase the number of independent plays.

**Decision rules to freeze.** The proposed practical gains are **two more completions per 100 eligible plays** and **0.25 additional net yards per play**. These are working coaching thresholds, open to revision before outcome analysis. Treat the two overall effects, two effects under a warning and two warning interactions as one six-test family. Use Holm-adjusted two-sided tests at 5% and conservative 99.17% intervals for the six contrasts. Call an increase supported only when the interval excludes zero in the favorable direction, overlap and bias checks pass and temporal results agree. Require the lower bound to clear the practical threshold for an actionable effect. Interactions must clear zero to claim special benefit. If an interval spans a useful gain and a loss, the answer is unresolved. A sufficiently narrow interval inside both practical bounds supports a negligible effect.

Keep ML results in their own corrected family. Retain the 0.005 Brier improvement requirement for completion prediction and check for worsening log loss. Use a proposed 0.05-yard reduction in per-play mean absolute error for the new net-yardage prediction task. Report each endpoint separately. The competition requires a credible regular-season Combine linkage. A useful football finding can stand on its own if the model fails that requirement.

## 5. What would support a causal claim?

**A controlled practice experiment.** Block repetitions by QB, receiver, intended route, intended depth, defensive call and cushion. At a common live landmark, randomly send the QB a private immediate or delayed cue with a half-second difference. Keep the cue concealed from the defense and WR. Measure actual release time and compliance. Counterbalance order and monitor learning and fatigue. In one drill keep the intended receiver fixed. In a separate team drill allow changes of target, pressure and scrambles. Log every eligible repetition, including misses, sacks, overrides and abandoned throws. Compare by assigned cue, even when the QB overrides it. Measure any pre-cue warning independently of assignment. This estimates the effect of the instruction in those drills. Generalizing to NFL games would need separate evidence.

**Power check.** An illustrative balanced experiment with independent repetitions, two-sided Bonferroni control for two outcomes and 80% power per outcome would require about **11,882 repetitions per arm** to detect a two-point completion gain at 50% baseline, or **29,640 per arm** to detect 0.25 yards using the rookie sample’s 9.87-yard standard deviation. This detects a difference from zero. Certifying a minimum useful gain is harder. These figures are not the power of the NFL study. Start with a pilot to measure paired differences, compliance and within-team correlation, then simulate sample size for the actual blocked design. A small practice session can validate the measurement and estimate larger effects.

## Implementation record

- **Completed** — Rebuilt the five decision clocks, estimated the chance of release, developed a predecision warning and checked support before comparing outcomes. The exact warning comparison stops at counts and uncertainty ranges. No receiver-specific timing effect qualifies.
- **Completed as retrospective diagnostics** — Weighted timing comparisons, backward regression, simulations allowing the target to change, separate early-release policies, exposure and sensitivity analyses, and the advanced ML and Combine benchmarks. The [notebook](WR_Quick_Throw_Separation.ipynb#Testing-the-release-decision) records the assumptions, results and failed tests. [Read the team results](ANALYSIS.md#does-throwing-earlier-help-the-offense).
- **Still external** — A randomized practice study and an untouched season. These would need new observations and have not been run.

Causal interpretation requires that each action is well defined, that comparable histories support both choices and that no unmeasured factor drives both the choice and outcome. The last assumption is particularly doubtful here. No result from this sample can establish that earlier throws improve every play.
