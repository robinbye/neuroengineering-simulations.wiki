# 2015: The geodesic synergy hypothesis

[Wiki home](Home) · [Big Picture](Big-picture) · next: [2018](Paper-2018-Visual-perception)

## Reference

Neilson, P. D., Neilson, M. D., & Bye, R. T. (2015). A Riemannian geometry
theory of human movement: The geodesic synergy hypothesis. *Human Movement
Science*, 44, 42–72. https://doi.org/10.1016/j.humov.2015.08.010

| | |
|---|---|
| Official page | [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0167945715300208) (subscription) |
| DOI | [10.1016/j.humov.2015.08.010](https://doi.org/10.1016/j.humov.2015.08.010) |
| PubMed | [26302481](https://pubmed.ncbi.nlm.nih.gov/26302481/) |
| Dates | Received 23 December 2014, revised 9 August 2015, accepted 11 August 2015, online 25 August 2015 |
| Keywords | multi-joint movement, trajectory planning, minimal effort, geometric control, nonlinear dynamics |
| Copyright | Elsevier. Not open access |

<details><summary>BibTeX</summary>

```bibtex
@article{NeilsonNeilsonBye2015,
  author  = {Neilson, Peter D. and Neilson, Megan D. and Bye, Robin T.},
  title   = {A {Riemannian} geometry theory of human movement: The geodesic synergy hypothesis},
  journal = {Human Movement Science},
  year    = {2015},
  volume  = {44},
  pages   = {42--72},
  doi     = {10.1016/j.humov.2015.08.010}
}
```
</details>

## The question

The body can move in far more ways than any task requires. The authors count
about 110 *elemental movements* that a person can control independently. How
does the brain reduce these to the few it needs, and how does it cope with the
way every moving part pushes on all the others?

## The idea

**Posture is a point in a curved space.** All possible configurations of the
body form a space with 116 dimensions: 110 for posture, 3 for where the head is
and 3 for how it is turned. The distance measure (the *metric*) in this space is
the mass-inertia matrix $`J(c)`$, which depends on the configuration $`c`$. It
measures kinetic energy:

```math
K = \tfrac{1}{2}\,\langle J(c)\,v,\,v\rangle
```

Because $`J`$ changes with posture, the space is curved.

**Geodesics are free motion.** Set a frictionless arm moving and leave it alone.
Its joints speed up and slow down as its inertia changes, as a skater spins
faster when pulling in the arms, but its kinetic energy stays constant. The path
it takes is a geodesic. No muscle force is needed to stay on it, so geodesics
are the paths of least effort. The path does not depend on the speed.

**A synergy is a surface made of geodesics.** The *geodesic synergy hypothesis*
says that to plan a movement, the brain picks a surface of low dimension inside
the big space, built from geodesics. Its dimension is the number of things the
person needs to control in the task (*control degrees of freedom*, CDOFs). All
other joints follow along, as the geometry dictates.

**Space and time are planned separately.** Choosing the surface is the spatial
plan. The temporal plan is how to move within it: a chain of short submovements,
planned about every 100 ms, each using as little acceleration as possible when
measured with the metric of the space.

**How the brain might do it.** Free-motion accelerations for each posture and
velocity (the *acceleration geodesic spray field*) are learned and stored in
memory. A *geodesic trajectory generator* (GTG) looks them up and integrates
them twice to get a movement. The paper presents this as a theory of what is
computed, not of how neurons do it.

The discussion also covers gravity, contact with the environment, the
equilibrium point hypothesis, and how the theory relates to the work of Biess
and colleagues, who use one path with many metrics where this theory uses many
synergies with one metric.

## The simulation

Section 8 applies the theory to the simplest useful case: an arm with a shoulder
and an elbow, moving in the horizontal plane. The space of postures then has two
dimensions, $`(\theta_1, \theta_2)`$. The dimensions and masses are those of
Biess et al. (2011):

| | Length (m) | Mass (kg) | Joint to centre of mass (m) | Moment of inertia (kg m²) |
|---|---|---|---|---|
| Upper arm | 0.30 | 2.52 | 0.142 | 0.019 |
| Forearm | 0.345 | 2.07 | 0.225 | 0.021 |

The mass-inertia matrix depends only on the elbow angle:

```math
J(\theta_2)=\begin{pmatrix} I_1+I_3+2I_5\cos\theta_2 & I_3+I_5\cos\theta_2\\ I_3+I_5\cos\theta_2 & I_3\end{pmatrix}
```

with $`I_1=I_{1x}+m_1a_1^2+m_2l_1^2`$, $`I_3=I_{2x}+m_2a_2^2`$ and
$`I_5=m_2l_1a_2`$. The free-motion accelerations follow from it:

```math
\begin{aligned}
\ddot\theta_1 &= \frac{I_5\sin\theta_2}{\det J}\left(J_{12}\dot\theta_1^2+2J_{22}\dot\theta_1\dot\theta_2+J_{22}\dot\theta_2^2\right)\\
\ddot\theta_2 &= -\frac{I_5\sin\theta_2}{\det J}\left(J_{11}\dot\theta_1^2+2J_{12}\dot\theta_1\dot\theta_2+J_{12}\dot\theta_2^2\right)
\end{aligned}
```

### Figure 6 (reproduced in Python)

![Figure 6 of the 2015 paper, redrawn in Python](images/hms2015_fig6.png)

Every line is a geodesic. Two thick axes cross at the starting posture, with the
hand at (0, 0.33) m from the shoulder. That is
$`\theta_1=0.4152`$ and $`\theta_2=2.0757`$ rad. At every 100 ms along an axis, a grid line sets
off at right angles.

| Panels | Right angles measured in | Start velocities |
|---|---|---|
| (a, b) | the plane of the hand | 0.2 m/s along $`x`$, and along $`y`$ |
| (c, d) | joint angles | 0.5 rad/s at the shoulder, and at the elbow |

**What to see:**

* Uneven gaps and bent lines show the warping. In an undistorted space, this
  would be a regular square grid.
* Free motion takes the hand along nearly straight paths, while the joint angles
  follow clearly curved ones (compare a with b).
* Both grids cover the same two-dimensional space. They are two ways of putting
  coordinates on it.

## Reproduce it

After the [setup](Reproduce-the-figures#setup), from `src/python`:

```
python figures/hms2015_fig6.py
```

This writes `output/hms2015_fig6.png` in a few seconds. Compare it with Figure 6 in
the paper.

| Step | Python | Matlab |
|---|---|---|
| Arm model and free motion | [`geodesics/arm.py`](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/geodesics/arm.py) | `HMS2015/gtg_hms2015.slx` |
| Grid and figure | [`figures/hms2015_fig6.py`](https://github.com/robinbye/neuroengineering-simulations/blob/main/src/python/figures/hms2015_fig6.py) | `HMS2015/gtggrid_hv.m` |

To follow one geodesic yourself:

```python
from geodesics.arm import Arm, simulate

arm = Arm()
start = arm.joint_angles((0, 0.33))          # hand 33 cm in front of the shoulder
path = simulate(arm, start, (0.5, 0.0), duration=1.0)
print(path.theta[-1])                        # joint angles after 1 s
print(path.xy[-1])                           # hand position after 1 s
```

```
[0.92946256 1.94040172]
[-0.152862    0.33298645]
```

**Try this.** Double the start velocity and halve the duration. The arm ends in
almost the same place, because the path of a geodesic does not depend on speed.

## Good to know

* **The curves are close to geodesics, not exact.** The simulator holds each
  acceleration for 50 ms, to imitate bursts of activity in the cortex at about
  20 per second. In the example above, the kinetic energy therefore drifts by
  0.9 % in one second instead of staying constant. Pass `hold=0.01` to `simulate` to
  come closer.
* **Two dimensions are a special case.** Here the surface fills the whole space,
  so all grid lines can be geodesics. In a larger space such a surface may not
  exist, and an approximation is needed. The [2021 paper](Paper-2021-Synergy-selection)
  takes this up.

## Works to read with it

* Biess, A., Flash, T., & Liebermann, D. G. (2011). Riemannian geometric approach
  to human arm dynamics, movement optimization, and invariance. *Physical Review
  E*, 83, 031927.
* Biess, A. (2013). Shaping of arm configuration space by prescription of
  non-Euclidean metrics with application to human motor control. *Physical Review
  E*, 87, 012729.
* Neilson, P. D., & Neilson, M. D. (2005). An overview of adaptive model theory:
  Solving the problems of redundancy, resources, and nonlinear interactions in
  human movement control. *Journal of Neural Engineering*, 2, S279–S312.
* Bye, R. T., & Neilson, P. D. (2008). The BUMP model of response planning:
  Variable horizon predictive control accounts for the speed-accuracy tradeoffs
  and velocity profiles of aimed movement. *Human Movement Science*, 27, 771–798.
