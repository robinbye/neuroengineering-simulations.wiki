# 2021: Synergy selection for visually-guided movement

[Wiki home](Home) · previous: [2018](Paper-2018-Visual-perception) · next: [2022](Paper-2022-Afterimages)

## Reference

Neilson, P. D., Neilson, M. D., & Bye, R. T. (2021). A Riemannian Geometry Theory
of Synergy Selection for Visually-Guided Movement. *Vision*, 5(2), 26.
https://doi.org/10.3390/vision5020026

| | |
|---|---|
| Official page | [MDPI](https://www.mdpi.com/2411-5150/5/2/26) (open access) |
| DOI | [10.3390/vision5020026](https://doi.org/10.3390/vision5020026) |
| PubMed | [34070234](https://pubmed.ncbi.nlm.nih.gov/34070234/), full text [PMC8163178](https://pmc.ncbi.nlm.nih.gov/articles/PMC8163178/) |
| Dates | Received 2 April 2021, accepted 8 May 2021, published 25 May 2021 |
| Keywords | Riemannian geometry; computational model; nonlinear dynamics; visual space; stereopsis; visually-guided movement; posture-and-place-encoded memory; movement synergies; behavioral goals; reinforcement learning |
| Licence | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

<details><summary>BibTeX</summary>

```bibtex
@article{NeilsonNeilsonBye2021,
  author  = {Neilson, Peter D. and Neilson, Megan D. and Bye, Robin T.},
  title   = {A {Riemannian} Geometry Theory of Synergy Selection for Visually-Guided Movement},
  journal = {Vision},
  year    = {2021},
  volume  = {5},
  number  = {2},
  pages   = {26},
  doi     = {10.3390/vision5020026}
}
```
</details>

## The question

You see a glass and reach for it. The goal is something you *see*, but the
movement happens in joints and muscles. How does the brain get from one to the
other, when both spaces are warped, and warped differently?

## The idea

This paper joins the [2015](Paper-2015-Geodesic-synergies) and
[2018](Paper-2018-Visual-perception) papers.

**A memory that links posture, place and sight.** What you see depends on where
your head is and how your body is posed. The paper describes a visual memory
divided into many parts, one for each combination of posture and place. All parts
share the metric of the 2018 paper. Images of your own body change with posture,
and images of other objects change with place, so the memory naturally splits
into two streams.

**Many postures, one image?** Different arm postures can put the hand in the
same spot, so the position of the hand alone does not tell the posture. Using
several points along the arm removes the ambiguity.

**A synergy is a local tool.** A synergy is again a surface made of
geodesics, with at most about ten control degrees of freedom. In a large space, a surface where *every*
geodesic stays inside may not exist. The paper builds one that is as close as
possible, which works well over a limited region. We therefore switch synergies
often during natural behaviour.

**Selection is learned.** Finding the synergy that leads from what you see now to
what you want to see is a hard mathematical problem. The paper proposes that the
brain solves it through trial and error, as *reinforcement learning* guided by an
internal model. An association memory learns to predict the outcome and to reduce
the error.

**Perception and action can part ways.** Movements are planned in the
early, sensory form of visual space. Illusions arise later, when knowledge
changes what we consciously see. This would explain why the hand is often not
fooled by an illusion that fools the eye.

Section 8 relates the theory to robotics, to optical flow and to other accounts
of synergies. Appendix A is a tutorial on Riemannian geometry, and a
good place to learn the mathematics.

## The simulation

Section 6.2 asks whether vision and posture can be matched one to one, although
both are warped. It uses the two-joint arm from 2015 and adds an eye, which
sees the hand from 0.18 m above the plane of the arm and 0.21 m to the left of
the shoulder.

### Figure 4 (reproduced in Python)

![Figure 4 of the 2021 paper, redrawn in Python](images/vision2021_fig4.png)

**[Turn panel (c) in 3D](https://robinbye.github.io/neuroengineering-simulations/#arm)** in your browser.

The same grid is shown in three spaces:

1. **(a) Joint angles.** A grid of geodesics from $`\theta_1=0.4152`$,
   $`\theta_2=2.0757`$ rad. The two axes start at 0.5 rad/s, one along each joint
   angle.
2. **(b) The hand in real space.** Each posture gives a hand position:
   $`x=l_1\cos\theta_1+l_2\cos(\theta_1+\theta_2)`$ and
   $`y=l_1\sin\theta_1+l_2\sin(\theta_1+\theta_2)`$.
3. **(c) The hand as seen.** Each position is converted to a direction of gaze
   $`(\theta,\phi)`$ and a perceived distance $`\ln r`$.

The coloured lines are the same in all panels.

**What to see:** the grid is bent and stretched on the way from (a) to (c), but it
never tears or folds. Every posture in the grid has its own place in the space
that is seen. The authors conclude that the brain can translate between
the two smoothly and in both directions, and they explain how this extends to an arm with
seven degrees of freedom.

## Reproduce it

After the [setup](Reproduce-the-figures#setup), from `src/python`:

```
python figures/vision2021_fig4.py
python figures/vision2021_fig4.py --unit cm     # the same in centimetres
```

Each takes a few seconds and writes an image to `output/`. See it
[next to the published figure](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/output/compare/vision2021_fig4.png).

| Step | Python | Matlab |
|---|---|---|
| Arm and geodesic grid | [`geodesics/arm.py`](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/geodesics/arm.py) | `Vision2021/gtg_hms2015.slx` |
| Gaze coordinates | [`geodesics/visual.py`](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/geodesics/visual.py) | `Vision2021/gtggrid_thetas.m` |
| Figure | [`figures/vision2021_fig4.py`](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/figures/vision2021_fig4.py) | `Vision2021/gtggrid_thetas.m` |
| Centimetre version | `--unit cm` | `Vision2021/centimeters/` |

To see where the hand appears to be:

```python
import numpy as np
from geodesics.arm import Arm, simulate
from geodesics.visual import cartesian_to_gaze

arm = Arm()
start = arm.joint_angles((0, 0.33))
path = simulate(arm, start, (0.5, 0.0), duration=1.0)

shoulder_from_eye = np.array([0.21, 0.0, -0.18])
hand = np.column_stack([path.xy, np.zeros(len(path.xy))]) + shoulder_from_eye
r, theta, phi = cartesian_to_gaze(hand).T
print(theta[0], phi[0], np.log(r[0]))        # as seen at the start
print(theta[-1], phi[-1], np.log(r[-1]))     # as seen after 1 s
```

```
1.0040671092713904 -0.4312864636835114 -0.842619812925191
1.40085874092988 -0.48952324219484306 -0.9602122924368537
```

## Good to know

* **The spacing in the published figure is slightly uneven.** Because of an
  indexing slip in the Matlab scripts, the grid lines on the backward half start
  at 90, 190, … ms instead of 100, 200, … ms. The hand is then 1.7 to 2.1 mm closer
  to the centre where these lines start. The figure script repeats this
  to match the paper (`published_2021_nodes=True`). Leave the option out for even
  spacing. It does not change the conclusion.
* **50 ms steps.** As in 2015, the curves are close to geodesics, not
  exact ones.
* **Only Figure 4 is a simulation of the model.** Synergy selection by
  reinforcement learning is described in the paper, but no program for it
  is part of this repository.
