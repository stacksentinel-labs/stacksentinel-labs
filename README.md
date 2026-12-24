![Stack Sentinel Labs · Cloud and platform engineering · DevSecOps, cloud security and cyber operations](banner.svg)

I’m a **Senior Cloud & Platform Engineer** with 12+ years in IT. I started in technical support and operations, moved through QA and .NET development, and now focus on modernizing cloud platforms and securing how teams deliver software.

I’ve led an observability migration across Kubernetes clusters, automated AWS provisioning with Terraform, and managed identity and access controls in regulated environments. My work in defensive cyber operations shapes how I approach incident response.

KubeBlackbox grew out of a question I care about when investigating failures. How much can you still prove after the affected pods are gone?

## KubeBlackbox  /  Platform engineering

**Can an incident recorder watch a Kubernetes rollout without being able to change it?** I tested that boundary by running a probe under the recorder’s service account in a disposable Kind cluster. It could list local pods. Kubernetes denied Secret reads, deployment changes and access to pods in another namespace.

[**Explore the platform →**](https://github.com/stacksentinel-labs/kubeblackbox-platform) · [Terraform for EKS](https://github.com/stacksentinel-labs/kubeblackbox-platform/tree/main/infra/aws) · [Helm chart](https://github.com/stacksentinel-labs/kubeblackbox-platform/tree/main/charts/kubeblackbox) · [CI results](https://github.com/stacksentinel-labs/kubeblackbox-platform/actions/workflows/verify.yml)

The [threat model](https://github.com/stacksentinel-labs/kubeblackbox-platform/blob/main/docs/security.md) covers the different privileges of the recorder and the deployment runner. The [recovery plan](https://github.com/stacksentinel-labs/kubeblackbox-platform/blob/main/docs/recovery.md) explains how to restore a single-writer database and verify that collection has resumed.

## KubeBlackbox  /  Kubernetes incident investigation

**A rollout cuts memory by 75% and ships a new image. Twenty-four seconds later, Kubernetes reports an OOM kill.** Which part of the diagnosis survives if the deployment history disappears?

[**Run the investigation →**](https://stacksentinel-labs.github.io/kubeblackbox-demo/) &nbsp; · &nbsp; [Source code](https://github.com/stacksentinel-labs/kubeblackbox-demo) &nbsp; · &nbsp; [Design decisions](https://github.com/stacksentinel-labs/kubeblackbox-demo/blob/main/DESIGN.md)

[![Incident timeline with configuration diff, evidence controls and next diagnostic check](https://raw.githubusercontent.com/stacksentinel-labs/kubeblackbox-demo/main/replay.png)](https://stacksentinel-labs.github.io/kubeblackbox-demo/)

### Where to start a code review

| Engineering question | Implementation |
| --- | --- |
| How do two deployments named `checkout-api` stay separate? | [Group observations by namespace and workload](https://github.com/stacksentinel-labs/kubeblackbox-demo/blob/main/src/analysis.ts) |
| When does an OOM kill support a configuration hypothesis? | [Compare the latest resource limits and check the direction of the change](https://github.com/stacksentinel-labs/kubeblackbox-demo/blob/main/src/diagnosis.ts) |
| What happens when telemetry is incomplete? | [Tests for missing events, namespace isolation and correlation boundaries](https://github.com/stacksentinel-labs/kubeblackbox-demo/blob/main/tests/replay.test.ts) |

The replay uses synthetic events. The platform tests run against real Kubernetes on Kind and a mocked AWS provider. The full recorder and environment-specific configuration remain private.
