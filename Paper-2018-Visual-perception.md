# 2018: Three-dimensional binocular visual perception

[Wiki home](Home) · previous: [2015](Paper-2015-Geodesic-synergies) · next: [2021](Paper-2021-Synergy-selection)

## Reference

Neilson, P. D., Neilson, M. D., & Bye, R. T. (2018). A Riemannian Geometry Theory
of Three-Dimensional Binocular Visual Perception. *Vision*, 2(4), 43.
https://doi.org/10.3390/vision2040043

| | |
|---|---|
| Official page | [MDPI](https://www.mdpi.com/2411-5150/2/4/43) (open access) |
| DOI | [10.3390/vision2040043](https://doi.org/10.3390/vision2040043) |
| PubMed | [31735906](https://pubmed.ncbi.nlm.nih.gov/31735906/), full text [PMC6836267](https://pmc.ncbi.nlm.nih.gov/articles/PMC6836267/) |
| Dates | Received 3 September 2018, accepted 27 November 2018, published 5 December 2018 |
| Keywords | visual space; Riemannian geometry; binocular vision; stereopsis; size perception; shape perception; place encoding; occlusions; computational model |
| Licence | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

<details><summary>BibTeX</summary>

```bibtex
@article{NeilsonNeilsonBye2018,
  author  = {Neilson, Peter D. and Neilson, Megan D. and Bye, Robin T.},
  title   = {A {Riemannian} Geometry Theory of Three-Dimensional Binocular Visual Perception},
  journal = {Vision},
  year    = {2018},
  volume  = {2},
  number  = {4},
  pages   = {43},
  doi     = {10.3390/vision2040043}
}
```
</details>

## The question

The space we see is not the space we are in. Things shrink with distance,
parallel rails seem to meet, and an approaching train seems to speed up. What is
the geometry of the space we see, before thinking and experience change it?

## The idea

**Start from the eye.** The size of an object's image on the retina is
inversely proportional to its distance $`r`$: twice as far away, half the size. The paper assumes that perceived space keeps
the shape of very small objects, so depth must shrink by the same factor as
width and height.

**That fixes the metric.** Lengths in perceived space are real lengths divided
by the distance from the *egocentre*, the point we seem to see from, between the
eyes:

```math
ds^2=\frac{dx^2+dy^2+dz^2}{r^2}
```

In gaze coordinates, with distance $`r`$, azimuth $`\theta`$ and elevation
$`\phi`$, this is

```math
ds^2=\frac{dr^2}{r^2}+\cos^2\!\phi\;d\theta^2+d\phi^2
```

**What follows from it:**

* Perceived distance is the logarithm of real distance, $`\ln r`$ (the paper's
  Figure 3). Faraway things are squeezed together, and the stars seem to lie on a dome.
* Angles are kept while sizes are not. The map from real to perceived space is
  *conformal*.
* Equal steps in the real world do not look equal. A real object that approaches
  at constant speed seems to loom and accelerate.

**From a metric to a visual memory.** The paper then builds a larger theory on
this. Images from both eyes are combined with an estimate of depth. As the gaze
moves around, they are collected in a memory for the place where the observer
stands. Many such memories, linked to the brain's map of places, give a view of
the whole environment. The paper compares this with Google Street View. It uses
the same geometry to describe how we see size, outline and shape, and how hidden
parts of objects can be filled in.

**How it relates to experiments.** People make systematic errors when they judge
whether lines are parallel or point at each other. The paper argues that these
fit the theory in kind, and that knowledge and expectation account for much of
the disagreement between studies. In its view, illusions such as the Ames room
come from such later processing, not from the basic geometry.

## The simulations

A geodesic in perceived space is a line that *looks* straight and is travelled
at a speed that *looks* constant. Drawing it in real space shows how strong the
distortion is. The equations (Equation 17 in the paper) are

```math
\ddot r=\frac{\dot r^2}{r},\qquad
\ddot\theta=2\tan\phi\;\dot\theta\dot\phi,\qquad
\ddot\phi=-\cos\phi\,\sin\phi\;\dot\theta^2
```

They have a simple solution: $`\ln r`$ changes at a constant rate while the
direction of gaze moves along a great circle at a constant rate. The Python tests
use this as an independent check.

Each figure sends out 36 geodesics from one point. The start velocities have unit
length and are 10° apart. Dots mark every 500 ms.

### Figure 5 (reproduced in Python): planes through the egocentre

![Figure 5 of the 2018 paper, redrawn in Python](images/vision2018_fig5.png)

The start is 1 m (a, c) or 5 m (b, d) straight ahead. Panels c and d zoom in, and
their arrows show the start velocities.

* Straight towards or away from the observer, the path is a straight line.
* Straight sideways, it is a circle around the observer.
* In every other direction, it is a *logarithmic spiral*.
* The lines bend more, and the dots spread faster, when the start is near. The
  distortion is strongest close to the observer.

### Figure 6 (reproduced in Python): at right angles to the line of sight

![Figure 6 of the 2018 paper, redrawn in Python](images/vision2018_fig6.png)

**[Turn this figure in 3D](https://robinbye.github.io/neuroengineering-simulations/#sphere)** in your browser.

All start velocities are at right angles to the line of sight. The start is 5 m
away, at eye level (a) or raised by 45° (b). The geodesics are great circles on a
sphere around the observer. Seen from the centre, such circles look straight.

### Figure 7 (reproduced in Python): a tilted plane

![Figure 7 of the 2018 paper, redrawn in Python](images/vision2018_fig7.png)

**[Turn this figure in 3D](https://robinbye.github.io/neuroengineering-simulations/#tilted)** in your browser.

(a) The start velocities lie in a vertical plane, which is tilted 45° from the
line of sight. The result is a mixture of circles and spirals, on a curved
surface. (b) The case from Figure 6b, over a shorter time, for comparison.

## Reproduce it

After the [setup](Reproduce-the-figures#setup), from `src/python`:

```
python figures/vision2018_fig5.py
python figures/vision2018_fig6.py
python figures/vision2018_fig7.py
```

Each takes a few seconds and writes an image to `output/`. Compare them with the
published figures: [5](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/output/compare/vision2018_fig5.png),
[6](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/output/compare/vision2018_fig6.png),
[7](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/output/compare/vision2018_fig7.png).

| Step | Python | Matlab |
|---|---|---|
| Geodesics | [`geodesics/visual.py`](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/geodesics/visual.py) | `Vision2018/simspherical.m`, `Vision2018/simcartesian.m`, `Vision2018/Simulink/gtgsimulink.slx` |
| Figure 5 | [`figures/vision2018_fig5.py`](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/figures/vision2018_fig5.py) | `Vision2018/fig5plot.m` |
| Figure 6 | [`figures/vision2018_fig6.py`](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/figures/vision2018_fig6.py) | `Vision2018/fig6plot.m` |
| Figure 7 | [`figures/vision2018_fig7.py`](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/figures/vision2018_fig7.py) | `Vision2018/fig7plotSC.m` |

To follow three geodesics yourself:

```python
import numpy as np
from geodesics.visual import simulate

start = (1.0, np.pi / 2, 0.0)                # 1 m straight ahead: r, theta, phi
away, sideways, between = (0, 1, 0), (1, 0, 0), (0.6, 0.8, 0)
paths = simulate(start, [away, sideways, between], duration=1.0)
print(np.linalg.norm(paths.xyz[:, -1], axis=1))   # distances after 1 s
```

```
[2.71828183 1.         2.22554093]
```

The first distance is $`e`$: moving straight away, the logarithm of the distance
grows by 1 each second. The second stays at 1 m, because that path is a circle.

## Good to know

* **Two sets of coordinates give the same curves.** `simulate` uses Cartesian
  coordinates by default. Gaze coordinates break down for paths that pass straight
  above or below the observer.
* **Figure 3, the logarithm curve,** has not been ported. Its Matlab files are in
  `Vision2018/logplots`.
