# 2022: Afterimage illusions and size constancy

[Wiki home](Home) · previous: [2021](Paper-2021-Synergy-selection) · next: [Big Picture](Big-picture)

## Reference

Neilson, P. D., Neilson, M. D., & Bye, R. T. (2022). The Riemannian Geometry
Theory of Visually-Guided Movement Accounts for Afterimage Illusions and Size
Constancy. *Vision*, 6(2), 37. https://doi.org/10.3390/vision6020037

| | |
|---|---|
| Official page | [MDPI](https://www.mdpi.com/2411-5150/6/2/37) (open access) |
| DOI | [10.3390/vision6020037](https://doi.org/10.3390/vision6020037) |
| PubMed | [35737424](https://pubmed.ncbi.nlm.nih.gov/35737424/), full text [PMC9231332](https://pmc.ncbi.nlm.nih.gov/articles/PMC9231332/) |
| Dates | Received 25 March 2022, accepted 16 June 2022, published 20 June 2022 |
| Keywords | Riemannian geometry; visual space; visually-guided movement; afterimage illusions; association memory network; size constancy |
| Licence | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

<details><summary>BibTeX</summary>

```bibtex
@article{NeilsonNeilsonBye2022,
  author  = {Neilson, Peter D. and Neilson, Megan D. and Bye, Robin T.},
  title   = {The {Riemannian} Geometry Theory of Visually-Guided Movement Accounts for Afterimage Illusions and Size Constancy},
  journal = {Vision},
  year    = {2022},
  volume  = {6},
  number  = {2},
  pages   = {37},
  doi     = {10.3390/vision6020037}
}
```
</details>

## The question

When a friend walks away, the image of them on your retina shrinks, yet they do
not seem to shrink. This is *size constancy*. An afterimage does the
opposite: its image on the retina is fixed, yet it seems to grow or shrink. Can
one theory explain both?

## The idea

The brain remembers how large the image of a thing should be, given
where it is, where you are and how your body is posed. It compares this
prediction with the image that arrives.

| The image on the retina | What is predicted | What you see |
|---|---|---|
| shrinks, as your friend walks away | the same shrinking | constant size |
| stays the same, as an afterimage on your approaching hand | growth | shrinking |

A change of size is seen only when the two disagree. The prediction comes from
the memory that links sight, posture and place in the
[2021 paper](Paper-2021-Synergy-selection), and the metric is the one from the
[2018 paper](Paper-2018-Visual-perception).

## The evidence it discusses

The paper has no new experiment. It goes through published ones and explains
each with the theory.

| Study | Finding | The paper's explanation |
|---|---|---|
| Linton (2021) | A target grew or shrank while the eyes turned inwards, as if it came from 50 to 25 cm. The turning of the eyes did not affect the size people reported | The targets were drawn to give the correct image on the retina however far the eyes turned. That cancels the warping of visual space, so no effect could be expected |
| Taylor (1941) | An afterimage of your own hand, seen in the dark, shrinks when the hand moves towards the face and grows when it moves away | The felt position of the hand changes the prediction, while the image stays fixed |
| Davies (1973) | With an afterimage of both hands, moving one hand away in the dark usually makes that hand vanish from the afterimage, while the other stays | No rescaling can make the fixed image fit the new posture of that hand |
| Hayhoe & Williams (1984) | An afterimage disappears when the eyes turn so far that it falls outside the normal field of view | Nothing has ever been seen there, so the memory holds no image to match |
| Carey & Allan (1996) | The effect is the same whether you move your hand yourself or someone moves it for you | The memory uses the felt posture, however it came about |
| Mon-Williams et al. (1997), Sperandio et al. (2013) | The turning of the eyes explains much of the effect | The eyes turn when the imagined task is to look at the hand. The effect can occur with or without it |
| Bross (2000) | The afterimage of the hand stops shrinking at some point | Very close to the face, the hand no longer fits in the field of view, so rescaling cannot match it |
| Ramsay et al. (2007) | Prisms that shift the view 10° sideways make no difference | The metric depends on distance, not on direction |
| Faivre et al. (2017) | The afterimage of a hand drifts towards a rubber hand that feels like one's own | Touch would have to be added to the memory. The 2021 paper suggests this extension |
| Zenkin & Petrov (2015) | The afterimage of a small card moves with the gaze. The afterimage of a whole room stays put | The room gives a sense of where you are, which a single card does not |

The closing section contrasts the theory with statistical accounts of
perception. In the authors' view, those describe conscious sight after
experience has shaped it, whereas movement relies on the earlier, sensory
geometry. They suggest measuring visual space through movements instead of
through reports of what people see.

## Simulation

This paper has no simulation, so there is no figure to reproduce. Its Figure 1
is a drawing that shows how circles and rays around the observer become a
straight grid in perceived space.

You can compute that map with the code from the 2018 paper. Moving along a
circle or a ray changes only one coordinate at a time:

```python
import numpy as np
from geodesics.visual import cartesian_to_gaze

points = [(0, 0.5, 0), (0, 1, 0), (0, 2, 0),        # along a ray
          (1, 0, 0), (0.5**0.5, 0.5**0.5, 0)]       # on the circle r = 1
for r, theta, phi in cartesian_to_gaze(points):
    print(f"theta = {np.degrees(theta):.0f} deg, ln r = {np.log(r) + 0.0:.3f}")
```

```
theta = 90 deg, ln r = -0.693
theta = 90 deg, ln r = 0.000
theta = 90 deg, ln r = 0.693
theta = 0 deg, ln r = 0.000
theta = 45 deg, ln r = 0.000
```

Along the ray, each doubling of the distance adds the same amount, 0.693, to the
perceived distance.

## Works to read with it

* Linton, P. (2021). Does vergence affect perceived size? *Vision*, 5, 33.
* Taylor, F. V. (1941). Change in size of the afterimage induced in total
  darkness. *Journal of Experimental Psychology*, 29, 75–80.
* Goodale, M. A., & Milner, A. D. (1992). Separate visual pathways for perception
  and action. *Trends in Neurosciences*, 15, 20–25.

References for the other studies are in the paper.
