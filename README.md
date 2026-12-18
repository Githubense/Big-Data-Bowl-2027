# Wide receiver separation on quick throws

On slants, outs and hitches, rookie wide receivers had more room at release on quick throws (1.1–2.0 seconds after the snap) than on later throws (2.1–3.0 seconds).

## Hypothesis

A quick release may take advantage of a brief opening. Would the receiver still be open half a second later?

## The problem

On quick throws, the primary defender was **0.39 yards farther from the receiver at the snap** than on later throws. We saw this across 2,286 comparable routes, including those where the pass went elsewhere. The quarterback may have thrown sooner because the receiver already had room.

## Proposed test

Adapt the defender simulation from [Ghostbusters](https://www.kaggle.com/competitions/nfl-big-data-bowl-2026-analytics/writeups/ghostbusters-back-off-man-im-a-data-scientist). Train a model on plays where the quarterback waited. Then pause a quick throw at release and compare the actual gap with the predicted gap to the same defender if the quarterback had waited half a second.

This can flag plays where throwing early may have preserved space. It cannot prove that timing alone caused the difference.

[Read the analysis and simulation results in the notebook](WR_Quick_Throw_Separation.ipynb)
