# Wide receiver separation on quick throws

**Does throwing half a second sooner improve catches or yards?** On 380 comparable targets, receivers had **0.77 more yards of separation** at release on quick throws. In a separate analysis of 5,351 NFL passes, the adjusted completion rate was **72.67% early versus 64.66% later**, a difference of **8.01 percentage points**.

Early passes were shorter. Among 5,045 passes at comparable distances, the gap was **0.02 points** after matching air yards. We found no reliable gain in net yards. The quarterback may have thrown early because he saw an opening.

**Can we predict a catch before release?** We froze the play 1.5 seconds after the snap. On 1,072 passes to the selected rookie receiver, boosted trees using NFL tracking reduced probability error by **3.51%** versus logistic regression (AUC **0.719**). Adding Combine sensors did not help.

[Model review](MODEL_REVIEW.md) · [Two-page PDF](Model_Review.pdf) · [Full timing analysis](ANALYSIS.md) · [Notebook](WR_Quick_Throw_Separation.ipynb)

## Did receivers start with more room?

We matched 2023–24 rookie receivers by route, alignment and coverage. Quick throws came 1.1–2.0 seconds after the snap and later throws came at 2.1–3.0 seconds. For each quick route, we compared the receiver's space with his average on matching later throws.

| Sample | Extra cushion at the snap | More room at the snap | More room at release |
|---|---:|---:|---:|
| All 2,286 matched routes | +0.39 yd (6.5%) | 452/840 (53.8%) | 499/840 (59.4%) |
| 380 passes to the matched WR | +0.85 yd (14.9%) | 96/166 (57.8%) | 106/166 (63.9%) |

The fractions count quick routes only. Among quick targets, **78.1%** had more room at release when they started with extra cushion, versus **44.3%** without it. The 0.39 yards describes starting space. It does not measure how far a defender moved.

![Starting cushion and separation at release for quick versus later throws](figures/matched-separation.png)

*After adjusting for starting cushion and game context, the difference was +0.77 yards on targets to 37 WRs (95% interval +0.31 to +1.23) and +0.71 across all routes. The primary defender at the snap and nearest defender at release can differ.*

## Does throwing earlier help the offense?

We compared **1,962 early and 3,389 later attempts** in 581 regular-season games from 2023–25. We paired releases at 1.6–2.0 seconds with releases exactly half a second later. For throws at 1.8 and 2.3 seconds, for example, we used movement through 1.7 seconds for both. The QB could target anyone.

| Team completion rate | Early | Later | Gap in percentage points |
|---|---:|---:|---:|
| Observed, 5,351 attempts | 72.94% | 64.77% | +8.17 |
| Adjusted for game context and movement | 72.67% | 64.66% | +8.01 |
| Equal weight per WR with both timings | 71.19% | 65.29% | +5.90 |
| Comparable distances, 5,045 attempts | 72.30% | 67.03% | +5.27 |
| Same 5,045 attempts, identical mix of air yards | 69.47% | 69.45% | +0.02 |

The 99.17% interval for the adjusted gap was **+4.26 to +11.85 points**. With equal WR weight it widened to **−2.37 to +13.26**. These intervals account for six comparisons. Early passes averaged **3.72 air yards** versus **6.85** after balancing recorded conditions.

![The completion gap fell from 5.27 to 0.02 percentage points when both groups had the same mix of air yards](figures/completions-depth.png)

*The final two rows use the same plays. Lines show 95% ranges from resampling receivers and games. After matching distance, the range was −3.47 to +3.49 points. Waiting can change which throw is available, so matching distance may also remove a genuine benefit of timing.*

<details>
<summary>Five-yard throws, playing time and yards after the catch</summary>

- Five-yard passes made up **16.6%** of early attempts versus **11.1%** of later attempts. Passes beyond ten yards accounted for **6.1%** versus **24.4%**.
- At exactly five air yards, **256/325 (78.8%)** early passes and **276/375 (73.6%)** later passes were caught. The gap was +5.17 points (95% interval −1.03 to +11.12). Net yards per attempt averaged 6.05 versus 5.66.
- On 108 completed five-yard targets with arrival data, median WR depth was **2.22 yards** at 1.5 seconds, **3.97** at release and **5.02** at arrival. Only 4 of 155 five-yard targets to the selected WR had that receiver already 4–6 yards downfield at 1.5 seconds.
- On 436 catches matched by route and air yards, quick passes averaged **3.57 yards after the catch** versus **3.13**. Removing one 80-yard gain reduced the difference from +0.44 yards to +0.01.
- Across 14,691 eligible plays including sacks and scrambles, the weighted comparison of releases half a second apart estimated **5.55 versus 6.14 net yards per play**. Giving each receiver equal weight changed the difference from −0.59 to +0.27 yards.

[Five-yard analysis](ANALYSIS.md#is-five-yards-a-reason-to-throw-early) · [Yards after the catch](ANALYSIS.md#did-receivers-gain-more-yards-after-the-catch) · [Playing time](ANALYSIS.md#does-throwing-earlier-help-the-offense)

</details>

## Which models predicted catches best?

**Before the throw.** Using data through 1.5 seconds, we predicted the chance of a catch if the quarterback threw to the selected receiver between 1.6 and 2.5 seconds. We held out entire receivers. Boosted trees scored 0.20290 Brier error versus 0.21027 for logistic regression. They beat regression in 174 of 200 retraining runs and cleared our 0.005 minimum in 88. The choice is provisional.

![Predicted and actual catch rates plus the effect of NFL movement, model choice and Combine sensors](figures/catch-at-15.png)

*Each group has 214 or 215 targets. The lines show 95% ranges when we resample receivers and games with forecasts fixed. The sensor comparison adds tracking to official tests and grades. In the highest group, 184 of 214 passes were caught. The [notebook](WR_Quick_Throw_Separation.ipynb#Predicting-a-catch-before-release) flags the remaining 30 plays for video review.*

**With release timing known.** The earlier experiment below used a different set of inputs. Its scores answer a separate question.

Of the 5,351 attempts, **1,072 (20.0%)** went to the rookie WR selected for tracking before we checked the target. We trained and tested catch models on those passes to **71 receivers**. We held out entire receivers during testing and tuned the models only on training data. Models knew when the QB released the ball.

| Model and inputs | Brier score ↓ | AUC ↑ |
|---|---:|---:|
| Logistic regression, NFL data | 0.205488 | 0.714 |
| Logistic regression with splines, NFL data | 0.205986 | 0.711 |
| **Gradient-boosted trees, NFL data** | **0.198383** | 0.736 |
| Trees plus official Combine measurements | 0.198565 | 0.735 |
| Add prospect grades | 0.198633 | 0.737 |
| Add Gauntlet and 40-yard dash speeds | 0.198859 | 0.735 |
| Add speed-out turn timing and entry speed | 0.199108 | 0.735 |

**Brier score** measures error in predicted catch probabilities. NFL-only trees reduced error by **3.46%** versus logistic regression. The 0.0071 improvement cleared our 0.005 minimum, but the result was inconclusive after accounting for multiple comparisons (adjusted p = 0.227).

**AUC** measures ranking. Given one completion and one incompletion, NFL-only trees ranked the completion higher about **73.6%** of the time. This is a different measure from accuracy on individual passes.

**Combine tracking** increased Brier error by **0.24%** relative to the model with official tests and grades. Shuffled sensor profiles matched or beat the real profiles in **73 of 100 tests**. NFL tracking already captures speed and movement during the play. The Combine measurements may overlap with those signals. With just 71 receivers, small additional benefits are hard to detect.

<details>
<summary>Season checks and playing time</summary>

We used two rounds of five receiver folds and three inner folds for tuning. Each season check trained on prior seasons. Lower Brier scores are better.

| Test | Logistic regression | NFL-only trees | Trees with tests, grades and sensors |
|---|---:|---:|---:|
| 2024, 365 targets | 0.20773 | 0.19978 | 0.20012 |
| 2025, 232 targets | 0.21307 | 0.20371 | 0.20279 |
| All targets, equal weight per receiver | 0.19689 | 0.18985 | 0.19187 |

Adding scouting data to NFL-only trees hurt slightly in 2024 and helped slightly in 2025. Neither change reached our 0.005 threshold.

</details>

## What did the simulations show?

On 850 plays where the QB waited, the gap shrank after **94.3%** of 2,568 warnings, versus **93.5%** for a straight-line forecast. Only **32.2%** of warnings ended with less than two yards of space. A shrinking gap can still leave room for a catch.

| Test | Estimate | Limitation |
|---|---|---|
| Replay 41 quick targets to 26 WRs with shrinking windows | **75.84%** catch probability now versus **64.91%** after 0.5 seconds, +0.75 receiving yards per target | The model kept the same receiver and pass depth. No delayed throw matched all conditions. |
| Double the odds of releasing early across 14,691 eligible plays | **+2.28 completions per 100 plays**, −0.01 net yards per play | This models a change in QB behavior. It cannot tell us which individual pass should leave earlier. |
| Apply the same change with the WR 4–6 yards downfield at 1.5 seconds | **+2.16 completions per 100 plays** versus **+2.38** elsewhere | The difference of −0.22 points was uncertain (−1.14 to +0.78). |

<details>
<summary>How we checked the simulations</summary>

The [defender replay](ANALYSIS.md#does-a-better-catch-model-change-the-result) used random forests for conditional density estimation (RFCDE) to simulate movement and ball flight. We ran 335,872 flight scenarios across 41 real targets and used logistic regression to predict catches. Receivers caught **36/41 (87.8%)**. With equal weight per WR, the observed rate was **85.26%**, so the model underestimated it by **9.42 points**.

In the broader warning study, only **21 receivers** appeared at both timings at a common clock. Our minimum was 30. Only three were targeted at both timings.

We also simulated two hypothetical scenarios with one million plays each. We designed both to reproduce the observed completion rates. In one, earlier timing helped and the observed gap was **7.97 points**. In the other, QBs chose easier openings early and the gap was **7.85 points**, even though the effect of timing was zero. These scenarios illustrate why the observed gap alone cannot establish causation.

</details>

---

**Use the model for film review.** The adjusted gap was **8.01 points** across 5,351 passes. On the 5,045 comparable passes it went from **5.27 to 0.02 points** after matching distance. The quarterback's other reads and much of the defense are unobserved. To test whether a faster release actually helps, randomly assign timing instructions in comparable practice reps and count every outcome, including sacks and scrambles.

For **Samsung Innovation Campus**, use the [1.5-second catch forecast](MODEL_REVIEW.md) as a prototype. Test it on a fresh season and compare the flagged misses with randomly selected misses to see whether coaches find more useful plays per hour.

For the **Big Data Bowl**, hold off on this proposal. The true Combine profiles lost or tied in **73%** of shuffle tests. Require sensors to improve Brier score by at least **0.005** over the best model without them, with consistent season results and a corrected p-value below **0.05**. All three seasons have been explored. Independent confirmation needs new data.

[Run the notebook](WR_Quick_Throw_Separation.ipynb#Run-the-notebook) · [Review the timing experiment](QUICK_THROW_PLAN.md)
