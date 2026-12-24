<img src="logo.png" width="88" alt="Stack Sentinel Labs logo">

# Stack Sentinel Labs

I’m a DevSecOps engineer with a .NET development background. I build tools that help teams investigate Kubernetes failures and review infrastructure changes.

## [KubeBlackbox · Interactive incident replay](https://stacksentinel-labs.github.io/kubeblackbox-demo/)

A rollout changes both the container image and the memory limit. Twenty-four seconds later, Kubernetes reports an OOM kill. Which change would you investigate first?

[Launch the replay](https://stacksentinel-labs.github.io/kubeblackbox-demo/) · [Explore the source](https://github.com/stacksentinel-labs/kubeblackbox-demo)

The demo lets you inspect the configuration diff, follow the failure timeline and check the evidence for recovery. It runs offline with three synthetic incidents. No cluster or credentials are required.

[![KubeBlackbox incident timeline](https://raw.githubusercontent.com/stacksentinel-labs/kubeblackbox-demo/main/replay.png)](https://stacksentinel-labs.github.io/kubeblackbox-demo/)

The demo includes the TypeScript analysis engine and tests for failure grouping, recovery and workload isolation. The wider project also includes a Kubernetes collector, Helm packaging and AWS infrastructure in Terraform.
