# Wide receiver separation on quick throws

[Read the full study in Jupyter](WR_Quick_Throw_Separation.ipynb) · [Competition data](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data)

On slants, outs and hitches, rookie receivers had more room when the quarterback threw quickly. The difference was still there when we compared the same receiver running the same route from the same alignment against man or zone coverage. A quarterback may also release the ball sooner because the receiver is already open.

| Intended targets, 2023–24 rookie regular seasons | Throws | Mean separation at release |
|---|---:|---:|
| Quick, 1.1–2.0 seconds after the snap | 279 | 3.82 yd |
| Later, 2.1–3.0 seconds after the snap | 460 | 3.24 yd |

On 380 comparable targets by 37 receivers, the adjusted difference was **+0.77 yards** (95% interval +0.31 to +1.23). Separation measures distance to the nearest defender at release. The defender used to measure the starting cushion can be a different player.

The notebook follows both players where tracking permits, checks playing-time bias and compares regression models with and without Combine tracking. It also tests a [ghost defender model](https://www.kaggle.com/competitions/nfl-big-data-bowl-2026-analytics/writeups/ghostbusters-back-off-man-im-a-data-scientist). On 29 quick targets suitable for simulating a half-second delay, the model and a simpler forecast flagged the same four plays. These are leads for film review. We found no reliable improvement from adding Combine tracking and no evidence sufficient to prescribe an earlier throw.

## Run the notebook

The saved notebook includes the report, figures and results. To rerun it, use **Python 3.12** and an authorized, extracted copy of the competition dataset. No other project files or cached datasets are needed.

1. Put these seven CSVs in a local `data/` folder beside the notebook, or set `BDB_DATA` to their directory. Keep the CSVs out of version control.

   ```text
   players.csv                 combine_results.csv
   games.csv                   combine_tracking.csv
   player_play.csv             game_tracking_2023.csv
   game_tracking_2024.csv
   ```

2. Create a fresh environment. These commands work on macOS and Linux.

   ```sh
   python3.12 -m venv .venv
   source .venv/bin/activate
   python -m pip install jupyterlab ipykernel==7.4.0 duckdb==1.5.6 pandas==2.3.3 numpy==2.5.5 scipy==1.18.1 scikit-learn==1.8.0 matplotlib==3.11.2 joblib==1.6.0 threadpoolctl==3.8.0
   python -m jupyter lab WR_Quick_Throw_Separation.ipynb
   ```

3. Select the Python kernel from that environment and choose **Restart Kernel and Run All Cells**. Allow several minutes for the forests and profile shuffles. Set `WORKERS = 1` in the notebook if memory is limited.

The final cell checks the sample counts and key estimates against the original study. Only the notebook and this README belong in the repository. The [competition rules](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/rules) govern access to the data and sharing of competition code.
