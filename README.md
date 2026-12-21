# Katydid Jumping Paper

This repository contains the data and analysis workflow used to study katydid jumping trajectories for a paper-style figure generation pipeline. The project combines trajectory coordinate CSV files, a metadata sheet, and a Jupyter notebook to compute kinematic quantities and generate plots.

## Overview

The workflow in this repository includes:

- Processing position-coordinate CSV files from high-speed video tracking
- Calculating derived metrics such as:
  - take-off speed
  - take-off angle
  - target distance
  - target angle
  - center-of-mass motion
  - body angle time series
- Producing publication-style figures for analysis and visualization

## Repository structure

- `Katydid plots for paper.ipynb` – main Jupyter notebook containing the analysis and plotting code
- `Katydid distance and angle.csv` – metadata and derived results table for the experiments
- `CSV files with position coordinates/` – folder containing per-trial trajectory CSV files

## Data description

The CSV files in the `CSV files with position coordinates/` folder contain frame-by-frame tracking coordinates for katydid body points. The metadata file links each trial to its corresponding CSV and includes experiment information such as:

- individual ID
- experiment type
- target geometry
- timing information
- pixel size
- body mass
- frame rate

## Analysis workflow

The notebook performs the following steps:

1. Loads the metadata table and trial CSV files
2. Applies a Butterworth low-pass filter to the tracking data
3. Computes center-of-mass position and motion-derived quantities
4. Estimates take-off speed and angle from the relevant time point
5. Calculates target distance and angle relative to the starting position
6. Generates plots for the paper and saves them as image files

## Requirements

The analysis is written in Python and relies on the following libraries:

- `numpy`
- `pandas`
- `scipy`
- `matplotlib`
- `seaborn`
- `Pillow` (for smooth zoom in the leg angle digitizer)

A typical Python environment with Jupyter installed should be sufficient.

## How to run

1. Open the repository in Jupyter Notebook or VS Code with the Python extension
2. Launch `Katydid plots for paper.ipynb`
3. Run the cells in order
4. The notebook will compute the derived metrics and generate figures

## Leg angle digitizer

Run `python leg_angle_digitizer.py` to open the threshold-frame digitizer. It
starts in the `Extracted threshold frames/` folder; use **Open image…** to choose
another PNG. Images are displayed at their original pixel resolution, with
scrollbars for large frames. Scroll over the image to zoom around the pointer;
press **R** or click **Reset zoom** to return to 100%. Click the right leg base,
joint, and tip, followed by the left leg base, joint, and tip. Use **Undo point**
or **Clear points** to correct selections.

The app displays each knee's interior base-joint-tip angle and the signed angle
from the rightward horizontal to the tip-to-base vector (positive angles point
upward in the image). **Save results…** exports a CSV for all fully digitized
frames in the current session and a folder of standalone annotated SVGs. Smooth
image zoom uses Pillow; install it in the active Python environment with
`python -m pip install Pillow` if it is missing.

To review and correct the existing start-frame digitizations, run
`python start_leg_digitizer.py`. It loads `K_ALL_start.csv` and the matching PNGs
from `Extracted threshold frames/` beside the script. Select a point name, then
click the image to set or move that point. The right leg is cyan and the left
leg is orange. Use **Clear right leg** or **Clear left leg** when a leg is not
digitized; cleared coordinates and angles are saved as blank CSV cells. **Save
K_ALL_start.csv** updates the original CSV and recalculates the knee and
tip-to-base angles for edited legs. The app does not save annotated images.
The same app can edit take-off digitizations by passing the matching CSV and
image folder, for example:

```powershell
python start_leg_digitizer.py --csv K_ALL_takeoff.csv --images "Extracted take-off frames"
```

To extract the frame at `start_takeoff(ms)` for each trial and overlay the
head-to-abdomen line (yellow), right leg (cyan), and left leg (magenta), run
`python make_start_takeoff_overlays.py`. To do the same at `takeofftime(ms)`
using the take-off leg coordinates, run
`python make_start_takeoff_overlays.py --phase takeoff`. The annotated PNGs are
written to `Start_takeoff_overlays/` or `Takeoff_overlays/`, respectively; the
source videos and CSV files are not changed.

## Notes

- The notebook is designed for reproducible analysis and figure generation from the provided CSV data
- Some outputs are saved as `.png` and `.svg` figures
- The repository is best suited for scientific data analysis and visualization workflows

## License

No explicit license is included in this repository. Please contact the repository owner for reuse or redistribution terms.
