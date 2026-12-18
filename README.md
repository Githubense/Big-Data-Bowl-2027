# Wide receiver separation on quick throws

## Hypothesis

A quick throw may take advantage of a brief opening. Would the receiver still be open half a second later?

## What we found

**1. Receivers had 0.57 yards more room on quick throws.** At release, the intended receiver averaged 3.82 yards from the nearest defender on quick throws and 3.24 yards on later throws. Outs showed the largest difference (1.02 yards).

![Quick throws showed more separation on outs, hitches and slants.](figures/separation-by-route.png)

*Figure 1. Of 739 passes to rookie wide receivers in the 2023 and 2024 regular seasons, 279 were quick (1.1–2.0 seconds after the snap) and 460 were later (2.1–3.0 seconds). Differences use unrounded averages.*

**2. The gap persisted on comparable plays.** We matched plays by receiver, route, alignment and coverage type. After accounting for starting space and play context, receivers still had **0.77 yards more separation** on quick throws.

![Adjusted separation was 0.77 yards greater for intended targets and 0.71 yards greater across all comparable routes.](figures/matched-separation.png)

*Figure 2. Circles show 380 passes to 37 receivers. Squares include all 2,286 comparable routes by 48 receivers, even when the pass went elsewhere. Lines show 95% confidence intervals.*

## The problem

On quick throws, the primary defender was already **0.39 yards farther away at the snap** across all comparable routes. For intended targets alone, that difference was 0.85 yards. The quarterback may have thrown sooner because the receiver already had room.

## Proposed simulation

Adapt the defender simulation from [Ghostbusters](https://www.kaggle.com/competitions/nfl-big-data-bowl-2026-analytics/writeups/ghostbusters-back-off-man-im-a-data-scientist). Train it on plays where the quarterback waited. Pause a quick throw at release and compare the actual gap with the predicted gap to the same defender if the quarterback had waited half a second.

This can flag plays where throwing early may have preserved space. It cannot prove that timing alone caused the difference.

[Read the analysis and simulation results in the notebook](WR_Quick_Throw_Separation.ipynb)
