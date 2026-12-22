# Katydid Jumping Dataset and Analysis

This repository contains high-speed-video recordings, tracked position data,
trial metadata, kinematic measurements, and statistical analyses for a study of
katydid jumping.

## Repository contents

| Path | Description |
|---|---|
| [`Code.ipynb`](Code.ipynb) | Jupyter notebook for kinematic calculations, mixed-effects and individual-level statistics, and figure generation |
| [`JumpKinematics.csv`](JumpKinematics.csv) | Main trial-level metadata and derived kinematics table (764 trials) |
| [`CSV files with position coordinates/`](CSV%20files%20with%20position%20coordinates/) | Tracked head and abdomen coordinates for 764 trials |
| [`mp4 videos/`](mp4%20videos/) | Source high-speed videos (766 files) |
| [`Statistics_IndividualLevelRegressions_Summary.csv`](Statistics_IndividualLevelRegressions_Summary.csv) | Individual-level linear regression summaries |
| [`Statistics_MixedEffectsModel_Summary.csv`](Statistics_MixedEffectsModel_Summary.csv) | Mixed-effects model coefficients and fit summaries |

## Experimental data

The main table describes distance and angle experiments, individual identity,
body measurements, target geometry, recording timing, trial conditions, and
derived kinematic variables.

Important columns include:

- `Individual ID`, `Experiment`, `filename`, `Mode`, `Condition`, and `Use for analysis`
- `bodylength(mm)`, `mass(g)`, `AL`, `framerate(Hz)`, and `pixelsize(m)`
- `start_takeoff(ms)`, `takeofftime(ms)`, and `touchdown(ms)`
- `TakeOffSpeed`, `TakeOffAngle`, `TargetDistance`, and `TargetAngle`
- `Speed_TimeSeries`, `Angle_TimeSeries`, and `BodyAngle_TimeSeries`
- `COM_x`, `COM_y`, body-angle values, leg angles, and ground-reaction vectors

The coordinate CSV files contain four columns:

```text
Head_x,Head_y,Abdomen_x,Abdomen_y
```

Coordinate values are stored in image pixels. The `filename` column in
`JumpKinematics.csv` identifies the matching coordinate CSV; for example,
`Katydid10_40a_0.9650g_13-02-2025.csv`.

## Analysis notebook

The notebook is organized into analysis and figure-generation sections:

- Distance-experiment kinematics and figures
- Angle-experiment kinematics and figures
- Body-angle, leg-angle, ground-reaction, jump-duration, center-of-mass, and
  acceleration analyses
- Individual-level ordinary least-squares regressions
- Mixed-effects models with individual ID as the grouping variable
- Summary tables for the Figures 2-5 analyses

The notebook reads `JumpKinematics.csv` from the repository root and writes
PNG/SVG figures and statistical summary CSV files to the notebook's working
directory.

Because the notebook includes repeated plotting and analysis sections, run it
from top to bottom in a clean Jupyter kernel. Keep the repository paths
unchanged unless you update the CSV paths in the relevant cells.

## How to run

Create a Python environment and install Jupyter plus the packages used by the
notebook:

```powershell
python -m pip install jupyter numpy pandas scipy matplotlib seaborn statsmodels plotly
```

From the repository root:

```powershell
jupyter notebook Code.ipynb
```

Alternatively, open `Code.ipynb` in VS Code and select a Python kernel. Run all
cells, or run the sections needed for a particular figure or analysis.

## Reproducing the outputs

1. Start with `JumpKinematics.csv` as the primary analysis table.
2. Use the `Use for analysis` column to restrict trials where a plot or model
   applies the inclusion criterion.
3. Run the relevant notebook section. The notebook filters by `Experiment`,
   `Individual ID`, `Condition`, and the selected kinematic variables.
4. Use the generated PNG/SVG files for vector or raster figure export.
5. Use or refresh the two CSV summary files after rerunning the statistics
   sections.

## Statistics

The repository includes two processed statistical outputs:

- `Statistics_IndividualLevelRegressions_Summary.csv` contains OLS regression
  results for individual katydids.
- `Statistics_MixedEffectsModel_Summary.csv` contains mixed-effects model
  summaries, including coefficients, standard errors, confidence intervals,
  variance components, likelihood, observation count, and group count.

The `Code.ipynb` notebook contains the code that performs these fits and
generates the corresponding figures.

## License

No explicit license is included. Reuse, redistribution, or publication of these
data and analyses requires permission from the repository owner.
