# Do quick throws create an offensive advantage?

**Should a quarterback throw now or wait half a second?** Earlier passes were caught more often, but they were shorter. We found no reliable gain in team yards. The quarterback may have thrown sooner because the receiver was already open.

[Printable report](Model_Review.pdf) · [Models and results](MODEL_REVIEW.md) · [Notebook](WR_Quick_Throw_Separation.ipynb) · [Detailed analysis](ANALYSIS.md)

## Does throwing earlier help the offense?

We used NFL Big Data Bowl 2027 tracking and regular-season outcomes to test whether throwing before a defender closes the gap improves catches and yards.

**Separation.** We matched 380 passes by rookie receiver, route, alignment and coverage. After adjusting for starting space and game context, the intended receiver had **0.77 yards more room at release** on quick throws.

![Starting space and separation at release](figures/matched-separation.png)

*In 2023–24, 106 of 166 quick targets (63.9%) had more room than the receiver's average on similar later throws. We compared 1.1–2.0 versus 2.1–3.0 seconds after the snap. The +0.39 yards measures starting space across all matched routes.*

**Catches.** On 5,351 passes to any teammate in 2023–25, we compared release times half a second apart, such as 1.8 versus 2.3 seconds. Adjusted completion rates were **72.67% early versus 64.66% later**. Passes averaged 3.72 versus 6.85 yards downfield.

![Completion gap before and after balancing pass distance](figures/completions-depth.png)

*On the same 5,045 comparable passes, balancing distance reduced the gap from +5.27 to +0.02 percentage points. Waiting can change which pass is available.*

## What did we train?

| Question | Model and result |
|---|---|
| Would the same pass work later? | Random forests simulated movement and flight. Logistic regression predicted catches and ridge regression predicted yards after a catch. On 41 plays with shrinking space, keeping the receiver and depth fixed favored throwing now by **10.93 percentage points and 0.75 yards per target**. |
| What if the target changes? | Separate forests used similar plays, including sacks and scrambles. Across 14,691 plays, they estimated **9.92 more completions per 100 decisions and 0.67 fewer team yards per play**. |
| When should the quarterback throw? | On 5,351 passes, boosted trees using game context and movement reduced catch probability error from 0.21321 to 0.21134 versus logistic regression. The gain missed our 0.005 threshold. Predicting an advantage for each play failed to beat one average gap. |

Waiting may open a longer pass to another teammate. That explains why the two simulations can disagree.

**Separate check.** At [1.5 seconds after the snap](MODEL_REVIEW.md#why-predict-a-catch-before-release), boosted trees reduced catch prediction error by 3.51% versus regression on 1,072 targets. This tests catch prediction alone. It cannot tell us whether to wait.

<details>
<summary>Five-yard throws, playing time and yards after the catch</summary>

At five yards the catch rates were 78.8% versus 73.6%, an uncertain difference. Removing one 80-yard gain cut the extra yards after the catch from 0.44 to 0.01 in 436 matched catches.

</details>

<details>
<summary>Season checks and playing time</summary>

We tested on receivers excluded from training. In a separate comparison, equal receiver weighting changed the yardage gap from −0.59 to +0.27. Combine tracking added no reliable value. All seasons have been explored.

</details>

<details>
<summary>How we checked the simulations</summary>

The 335,872 simulated flights reused 41 throws. The model underestimated the early catch rate by 9.42 points. No delayed throw matched all conditions.

</details>

## What is missing?

Only 21 receivers had both timings when the model predicted a shrinking gap. We needed 30. Use these warnings for video review. Before recommending a release time, test on new games and randomly assign timing cues in comparable practice plays, counting every outcome.
