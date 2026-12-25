*This repository is in honour of the late Peter D. Neilson and his wife Megan D. Neilson.*

# The Riemannian Geometry Theory of Human Movement and Visual Perception

> **Warning:** This Python port from the original Matlab and Simulink programs and the wiki were
> automatically created by Claude, an AI model from Anthropic, with
> [Robin T. Bye](https://github.com/robinbye) guiding the process. Claude has run the code and its automatic tests, and
> all of them pass. The arm movements agree with the saved Matlab curves to within
> rounding error, and the paths in visual space to within 0.04 %
> ([details](Reproduce-the-figures#run-the-tests)). The authors have not yet run and tested the code themselves. Because the code
> and the wiki were generated automatically by an AI model, they may contain mistakes
> that have not been noticed yet. Where they differ from the published papers or the original
> programs, trust the originals.

This wiki explains the four papers by Peter D. Neilson, Megan D. Neilson and
Robin T. Bye, and shows how to run the code behind their simulation figures.

**In one paragraph.** The body and the eye both distort space. Moving a limb is
harder in some directions and postures than in others, because its inertia
changes as it moves. A thing looks smaller the further away it is, because its
image on the retina shrinks. Both distortions can be described in the same way,
as a curved (Riemannian) space with its own way of measuring length. In such a
space the natural paths are *geodesics*, the counterpart of straight lines. The
papers use them to explain how we choose movements, how we see depth and size,
and how the two are connected.

**[Try it in your browser: moving objects as we see them](https://robinbye.github.io/neuroengineering-simulations/air-hockey/)**.
Watch or drag a puck and see how its size, speed and path look to an observer,
or let the arm of the 2015 paper hit it into the goal. You can also watch a thrown ball,
which gravity pulls down, and an arm with four joint angles that catches it.

**[Turn the 3D figures yourself](https://robinbye.github.io/neuroengineering-simulations/)**:
the original interactive figures, Figures 6 and 7 of the 2018 paper and
Figure 4 of the 2021 paper.

## The papers

1. Neilson, P. D., Neilson, M. D., & Bye, R. T. (2015). A Riemannian geometry theory of human movement: The geodesic synergy hypothesis. *Human Movement Science*, 44, 42–72.
   [doi:10.1016/j.humov.2015.08.010](https://doi.org/10.1016/j.humov.2015.08.010) · [wiki page](Paper-2015-Geodesic-synergies)
2. Neilson, P. D., Neilson, M. D., & Bye, R. T. (2018). A Riemannian Geometry Theory of Three-Dimensional Binocular Visual Perception. *Vision*, 2(4), 43.
   [doi:10.3390/vision2040043](https://doi.org/10.3390/vision2040043) · [wiki page](Paper-2018-Visual-perception)
3. Neilson, P. D., Neilson, M. D., & Bye, R. T. (2021). A Riemannian Geometry Theory of Synergy Selection for Visually-Guided Movement. *Vision*, 5(2), 26.
   [doi:10.3390/vision5020026](https://doi.org/10.3390/vision5020026) · [wiki page](Paper-2021-Synergy-selection)
4. Neilson, P. D., Neilson, M. D., & Bye, R. T. (2022). The Riemannian Geometry Theory of Visually-Guided Movement Accounts for Afterimage Illusions and Size Constancy. *Vision*, 6(2), 37.
   [doi:10.3390/vision6020037](https://doi.org/10.3390/vision6020037) · [wiki page](Paper-2022-Afterimages)

## Pages

| Page | What it covers |
|---|---|
| [The Big Picture](Big-picture) | How the papers fit together, the idea they share, and how far it generalises |
| [2015: The geodesic synergy hypothesis](Paper-2015-Geodesic-synergies) | Movement. Simulation: Figure 6 |
| [2018: Binocular visual perception](Paper-2018-Visual-perception) | Vision. Simulations: Figures 5, 6 and 7 |
| [2021: Synergy selection for visually-guided movement](Paper-2021-Synergy-selection) | Movement and vision together. Simulation: Figure 4 |
| [2022: Afterimage illusions and size constancy](Paper-2022-Afterimages) | The theory tested against published experiments. No simulation |
| [Reproduce the figures](Reproduce-the-figures) | Setup, commands, tests, and which Matlab file became which Python file |
| [Glossary](Glossary) | The terms in plain words |

**New to the theory?** Read [The Big Picture](Big-picture) first, then the
papers in order. **Only here for the figures?** Go to
[Reproduce the figures](Reproduce-the-figures).

## The papers at a glance

| Year | Space | What makes it curved | Main claim |
|---|---|---|---|
| 2015 | Postures of the body | Inertia changes with posture | A coordinated movement follows geodesics, so it needs the least muscular effort |
| 2018 | What the eyes see | Image size falls with distance | Perceived space is a warped copy of the real one, with distance squeezed to its logarithm |
| 2021 | Both, joined by a memory | Both of the above | A visual goal can be turned into a least-effort movement by learned selection of a synergy |
| 2022 | What the eyes see | As in 2018 | We see a change of size only when the retinal image differs from the one the brain expects |

Each paper page has the full reference, official links and a BibTeX entry.

## How to read this wiki

* The summaries are written for this wiki. The papers are the authority: where a
  page and a paper differ, trust the paper, unless the page says that it
  reports a check of its own.
* Section, figure and equation numbers refer to the published papers.
