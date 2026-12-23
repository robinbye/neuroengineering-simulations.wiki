# Reproduce the figures

[Wiki home](Home) · [Python guide](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/README.md)

The Python code needs neither Matlab nor Simulink. The original Matlab programs
are in `src/matlab`.

## Setup

You need Python 3.10 or newer, and Git. In a terminal:

```
git clone https://github.com/robinbye/neuroengineering-simulations.git
cd neuroengineering-simulations/src/python
python3 -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate
pip install -e ".[test]"
```

Next time, only go to the folder and run the `activate` line again.

## Make the figures

Run these from `src/python`. Each takes a few seconds and writes an image to
`output/`.

| Paper and figure | Command | Matlab original (in `src/matlab`) |
|---|---|---|
| [2015](Paper-2015-Geodesic-synergies), Figure 6 | `python figures/hms2015_fig6.py` | `HMS2015/gtggrid_hv.m` |
| [2018](Paper-2018-Visual-perception), Figure 5 | `python figures/vision2018_fig5.py` | `Vision2018/fig5plot.m` |
| [2018](Paper-2018-Visual-perception), Figure 6 | `python figures/vision2018_fig6.py` | `Vision2018/fig6plot.m` |
| [2018](Paper-2018-Visual-perception), Figure 7 | `python figures/vision2018_fig7.py` | `Vision2018/fig7plotSC.m` |
| [2021](Paper-2021-Synergy-selection), Figure 4 | `python figures/vision2021_fig4.py` | `Vision2021/gtggrid_thetas.m` |
| The same in centimetres | `python figures/vision2021_fig4.py --unit cm` | `Vision2021/centimeters/` |

The [2022](Paper-2022-Afterimages) paper has no simulation figure.

Each Matlab folder is named after the journal and year of its paper. `HMS` is
*Human Movement Science*.

## Compare with the published figures

The folder [`output/compare`](https://github.com/robinbye/neuroengineering-simulations/tree/main/src/python/output/compare) shows the *Vision*
figures next to the published ones. To make these again, run
`python figures/compare.py`, which downloads the published figures. The 2015
paper is not open access, so its figure is not included.

The curves match. Fonts, arrows and spacing differ slightly, because the figures
are drawn with Matplotlib.

## Run the tests

```
pytest
```

All 26 tests pass. The main ones compare the results with the original Matlab
curves and with the mathematics:

| What is compared | With what | Largest difference |
|---|---|---|
| Arm: every curve in Figure 6 (2015) and Figure 4 (2021) | the curves saved in Matlab | 2 × 10⁻¹³, which is rounding error |
| Visual space: every set of paths in Figures 5 to 7 (2018) | an exact formula for the equations | 0.00004 % |
| Visual space: five saved Matlab figures | the curves saved in Matlab | 0.04 % |

The 0.04 % comes from Matlab's own step-by-step solution, which was run with a
looser tolerance: the exact formula differs from the Matlab curves by the same
amount. Other tests check the arm's geometry, the conversions between coordinates, and
that the arm's kinetic energy becomes constant as the time step shrinks, as it
should on a geodesic.

The tests show that the Python code solves the same equations as the Matlab
programs. They do not test the theory itself.

## How the code is organised

| File | Contents |
|---|---|
| [`geodesics/arm.py`](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/geodesics/arm.py) | `Arm`: sizes, masses, inertia, hand position. `simulate`: one geodesic. `geodesic_grid`: an axis with grid lines |
| [`geodesics/visual.py`](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/geodesics/visual.py) | `simulate`: geodesics by numerical integration. `exact`: the same by formula. `fan`: start directions. Conversions between gaze and Cartesian coordinates |
| [`geodesics/plotting.py`](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/geodesics/plotting.py) | Drawing helpers |
| [`figures/`](https://github.com/robinbye/neuroengineering-simulations/tree/main/src/python/figures) | One script for each figure |
| [`tests/`](https://github.com/robinbye/neuroengineering-simulations/tree/main/src/python/tests) | The tests |

## Change something

Each figure script is short. Some things to try:

| Question | What to change |
|---|---|
| What if the forearm were heavier? | `Arm(m2=4.0)` instead of `Arm()` in `hms2015_fig6.py`. This changes the mass only, so change `i2` as well for a realistic arm |
| What do exact geodesics look like? | add `hold=0.01` to `simulate` |
| What does the grid look like from another posture? | the hand position in `arm.joint_angles((0.0, 0.33))` |
| What does an object 2 m away look like? | the start `(r, theta, phi)` in the 2018 scripts, with angles in radians |

The figure scripts have fixed axis limits, so a large change may need new limits
as well. They also overwrite the images in `output/`. To get the original
images back, run `git checkout output`.

## Differences from an ideal simulation

These are kept on purpose, so that the figures match the papers:

* **50 ms steps in the arm model** (2015 and 2021). See
  [the 2015 page](Paper-2015-Geodesic-synergies#good-to-know).
* **Uneven grid spacing in the 2021 Figure 4.** See
  [the 2021 page](Paper-2021-Synergy-selection#good-to-know).

## If something goes wrong

| Problem | Likely cause |
|---|---|
| `No module named 'geodesics'` | The environment is not active, or `pip install -e ".[test]"` was not run |
| `hand position … is out of reach` | The hand must be between 4.5 and 64.5 cm from the shoulder |
| `compare.py` fails | There is no internet connection, or the journal's website has changed |
