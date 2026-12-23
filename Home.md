# Wiki: a Riemannian geometry theory of movement and vision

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

## Pages

| Page | What it covers |
|---|---|
| [The big picture](Big-picture) | How the papers fit together, the idea they share, and how far it generalises |
| [2015: The geodesic synergy hypothesis](Paper-2015-Geodesic-synergies) | Movement. Simulation: Figure 6 |
| [2018: Binocular visual perception](Paper-2018-Visual-perception) | Vision. Simulations: Figures 5, 6 and 7 |
| [2021: Synergy selection for visually-guided movement](Paper-2021-Synergy-selection) | Movement and vision together. Simulation: Figure 4 |
| [2022: Afterimage illusions and size constancy](Paper-2022-Afterimages) | The theory tested against published experiments. No simulation |
| [Reproduce the figures](Reproduce-the-figures) | Setup, commands, tests, and which Matlab file became which Python file |
| [Glossary](Glossary) | The terms in plain words |

**New to the theory?** Read [The big picture](Big-picture) first, then the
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
