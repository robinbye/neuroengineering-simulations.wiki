# Glossary

[Wiki home](Home)

Plain-language explanations. The papers give the exact definitions.

| Term | Meaning |
|---|---|
| **Afterimage** | What you keep seeing after a bright flash. Its image is fixed on the retina |
| **Association memory** | A network that learns to recall one thing from another, such as a view from a posture |
| **CDOF**, control degree of freedom | One of the few quantities a person controls in a task. The number of CDOFs is the dimension of the synergy |
| **Configuration space** | The space of all postures, together with the place and orientation of the head. One point is one configuration |
| **Conformal map** | A map that keeps angles but not sizes |
| **Curvature** | How far a space departs from being flat, measured from within it |
| **Cyclopean eye** | An imagined single eye midway between the two real ones |
| **Egocentre** | The point we seem to see from, midway between the eyes |
| **Elemental movement** | A movement a person can learn to make on its own. The papers count about 110 |
| **Emmert's law** | An afterimage looks larger when it is seen against a more distant surface |
| **Geodesic** | The counterpart of a straight line in a curved space: no turning, and constant speed as measured there |
| **Geodesic spray field** | A table of accelerations: for each point and velocity, the acceleration that keeps you on a geodesic |
| **GTG**, geodesic trajectory generator | The part of the model that turns a start point and velocity into a geodesic. In Matlab it is a Simulink model |
| **Mass-inertia matrix** | How heavy each joint feels, and how the joints push on each other, in a given posture |
| **Metric** | The rule for measuring small lengths at each point of a space |
| **Place encoding** | Storing what is seen together with where the observer was |
| **Proprioception** | Feeling the posture of the body without looking |
| **Reinforcement learning** | Learning by trial and error, guided by reward |
| **Riemannian geometry** | The mathematics of curved spaces that have a metric |
| **Size constancy** | Seeing an object keep its size although its image on the retina changes |
| **Submanifold** | A smooth curve or surface inside a larger space |
| **Synergy** | A coordinated way of moving many joints together. Here: a surface built from geodesics |
| **Totally geodesic** | Said of a surface where every geodesic that starts along it stays in it |
| **Vergence** | The turning of the eyes towards each other to look at something near |
| **Zero-order hold** | Sampling a signal and keeping the value until the next sample. The arm model does this every 50 ms |

## Symbols

| Symbol | Meaning |
|---|---|
| $`\theta_1,\ \theta_2`$ | shoulder and elbow angle (arm model) |
| $`r,\ \theta,\ \phi`$ | distance, azimuth and elevation of gaze (visual space) |
| $`J`$ | mass-inertia matrix, the metric of the arm |
| $`g`$ | metric of visual space |
| $`\ln r`$ | perceived distance |

Beware that $`\theta`$ means a joint angle in one model and a direction of gaze in
the other, as in the papers.
