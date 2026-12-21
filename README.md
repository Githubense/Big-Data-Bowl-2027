# Wide receiver separation on quick throws

**Does throwing half a second sooner improve catches or yards?** Receivers had more room on early throws. The QB may have thrown sooner because he saw an opening. We found no reliable yardage gain.

**Project decision.** Catch prediction is feasible for Samsung Innovation Campus. Hold off on a Big Data Bowl entry. Combine tracking hasn't reliably improved predictions, and the evidence is too weak to recommend a release time.

[Full analysis and 46 figures](ANALYSIS.md) · [Notebook](WR_Quick_Throw_Separation.ipynb) · [Study design](QUICK_THROW_PLAN.md)

## Models tested

We predicted catches on **1,072 passes to 71 rookie receivers** in the 2023–25 regular seasons. Each test receiver was excluded from training. The Brier score measures error in predicted catch probability. Lower is better.

| Model | Brier score |
|---|---:|
| Logistic regression, NFL data | 0.20549 |
| Logistic regression with splines, NFL data | 0.20599 |
| **Gradient-boosted trees, NFL data** | **0.19838** |
| Trees with NFL data, official Combine tests and prospect grades | 0.19863 |
| Same model plus Combine speeds and speed-out mechanics | 0.19911 |

NFL-only trees improved on basic regression by 0.0071, above our 0.005 minimum. The result was inconclusive after correcting for multiple comparisons (adjusted p = 0.227). Shuffled sensor profiles matched or beat the real ones in 73 of 100 tests.

**Next test for film review.** At 1.5 seconds after the snap, predict a catch if the selected WR gets the pass. The models above knew the release timing. Rerun regression and boosted trees on identical plays with that information hidden. Add sensors last. Require a Brier improvement of at least 0.005 over the best model without sensors, consistent season results and a corrected p-value below 0.05. All three seasons have been explored, so independent confirmation needs new data.

## Does throwing earlier help the offense?

On matched targets, the receiver had **0.77 more yards of separation at release** after adjusting for starting cushion and play context (95% interval +0.31 to +1.23).

![Starting cushion and separation at release on quick versus later throws](figures/matched-separation.png)

*380 targets to 37 receivers in 2023–24, matched by receiver, route, alignment and coverage. Quick throws took 1.1–2.0 seconds and later throws 2.1–3.0. Lines show 95% intervals. The nearest defender can change during the play.*

Earlier passes were shorter. Matching pass distances reduced the completion gap from **5.27 to 0.02 percentage points**. Waiting may change which pass is available, so matching distance cannot settle causation.

![Completion rates after matching air yards were 69.47% early and 69.45% later](figures/completions-depth.png)

*The same 5,045 team passes in both rows, 2023–25. Releases at 1.6–2.0 seconds were compared with releases exactly half a second later. Lines show 95% resampling ranges.*

[Defender simulations](ANALYSIS.md#does-a-better-catch-model-change-the-result) used random forests for conditional density estimation (RFCDE) on 41 quick targets with shrinking windows. The catch model favored throwing now by 10.9 percentage points but missed the observed quick catch rate by 9.4 points. No delayed throw matched all conditions.

[Five-yard throws](ANALYSIS.md#is-five-yards-a-reason-to-throw-early) · [Playing time and net yards](ANALYSIS.md#does-throwing-earlier-help-the-offense) · [How to run the notebook](WR_Quick_Throw_Separation.ipynb#Run-the-notebook)
