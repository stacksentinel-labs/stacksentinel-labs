![Trestlefield Systems · Cloud and platform engineering · DevSecOps, cloud security and cyber operations](banner.svg)

**Trestlefield Systems** develops cloud infrastructure and software for Kubernetes incident response. KubeBlackbox preserves a timeline of deployment changes and failures so engineers can investigate after the affected pods are gone.

[Company website](https://trestlefield.github.io/) · [Interactive demo](https://trestlefield.github.io/kubeblackbox-demo/) · [Platform architecture](https://github.com/trestlefield/kubeblackbox-platform)

## KubeBlackbox  /  Platform engineering

**Can an incident recorder watch a Kubernetes rollout without being able to change it?** A probe running under the recorder’s service account listed local pods in a disposable Kind cluster. Kubernetes authorization checks confirmed that the same account could not read Secrets, patch deployments or list pods in another namespace.

[**Explore the platform →**](https://github.com/trestlefield/kubeblackbox-platform) · [Terraform for EKS](https://github.com/trestlefield/kubeblackbox-platform/tree/main/infra/aws) · [Helm chart](https://github.com/trestlefield/kubeblackbox-platform/tree/main/charts/kubeblackbox) · [CI results](https://github.com/trestlefield/kubeblackbox-platform/actions/workflows/verify.yml)

The [threat model](https://github.com/trestlefield/kubeblackbox-platform/blob/main/docs/security.md) covers the different privileges of the recorder and the deployment runner. The [recovery plan](https://github.com/trestlefield/kubeblackbox-platform/blob/main/docs/recovery.md) explains how to restore a single-writer database and verify that collection has resumed.

## KubeBlackbox  /  Kubernetes incident investigation

**A rollout cuts memory by 75% and ships a new image. Twenty-four seconds later, Kubernetes reports an OOM kill.** Which part of the diagnosis survives if the deployment history disappears?

[**Run the investigation →**](https://trestlefield.github.io/kubeblackbox-demo/) &nbsp; · &nbsp; [Source code](https://github.com/trestlefield/kubeblackbox-demo) &nbsp; · &nbsp; [Design decisions](https://github.com/trestlefield/kubeblackbox-demo/blob/main/DESIGN.md)

[![Incident timeline with configuration diff, evidence controls and next diagnostic check](https://raw.githubusercontent.com/trestlefield/kubeblackbox-demo/main/replay.png)](https://trestlefield.github.io/kubeblackbox-demo/)

### Implementation details

| Engineering question | Implementation |
| --- | --- |
| How do two deployments named `checkout-api` stay separate? | [Group observations by namespace and workload](https://github.com/trestlefield/kubeblackbox-demo/blob/main/src/analysis.ts) |
| When does an OOM kill support a configuration hypothesis? | [Compare the latest resource limits and check the direction of the change](https://github.com/trestlefield/kubeblackbox-demo/blob/main/src/diagnosis.ts) |
| What happens when telemetry is incomplete? | [Tests for missing events, namespace isolation and correlation boundaries](https://github.com/trestlefield/kubeblackbox-demo/blob/main/tests/replay.test.ts) |

The replay uses synthetic events. The platform tests run against real Kubernetes on Kind and a mocked AWS provider. The full recorder and environment-specific configuration remain private.
