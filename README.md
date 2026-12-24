![Trestlefield Systems · Cloud and platform engineering](banner.svg)

**Trestlefield Systems** develops cloud infrastructure and software for Kubernetes incident response.

[Company website](https://trestlefield.github.io/) · [Interactive demo](https://trestlefield.github.io/kubeblackbox-demo/) · [Engineering notes](https://trestlefield.github.io/engineering.html)

## KubeBlackbox

KubeBlackbox preserves a timeline of deployment changes and failures so engineers can investigate after the affected pods are gone.

**A rollout cuts the memory limit by 75% and ships a new image. Twenty-four seconds later, Kubernetes reports an out-of-memory kill.** What can the incident timeline establish if the deployment history disappears?

[![Explore a synthetic checkout incident and review its timeline](https://trestlefield.github.io/replay.png)](https://trestlefield.github.io/kubeblackbox-demo/)

[Run the investigation](https://trestlefield.github.io/kubeblackbox-demo/) · [Read the case study](https://trestlefield.github.io/engineering.html#incident)

The replay lets visitors explore three synthetic incidents and remove evidence sources to compare prerecorded outcomes. No account or cluster is required.

## Engineering studies

| Question | Evidence |
| --- | --- |
| Can the recorder change a deployment? | [Kubernetes permissions test](https://trestlefield.github.io/engineering.html#access) |
| How do infrastructure requirements change between environments? | [Cloud design tradeoffs](https://trestlefield.github.io/engineering.html#infrastructure) |
| What happens when an image signature is checked with the wrong key? | [Release verification](https://trestlefield.github.io/engineering.html#delivery) |
| How can operators tell whether collection has resumed? | [Recovery criteria](https://trestlefield.github.io/engineering.html#recovery) |

The access checks ran in a disposable Kubernetes cluster. Infrastructure tests used a simulated AWS provider.
