## Prerequisites

The following are required to run Express.
1. A Kubernetes cluster.
1. The Helm client with Tiller running on the cluster.

### Kubernetes cluster

To use Express you must have access to a Kubernetes cluster. If you do not have access to a Kubernetes cluster, details on the following can be used to ensure you are [Picking the Right Solution](https://kubernetes.io/docs/setup/pick-right-solution/). Kubernetes 1.8 or 
* You must also have `kubectl` installed and configured to access the cluster on your local machine.

### Kubernetes Helm

Helm must be installed and configured on the Kubernetes cluster before Express can be installed. The Helm [Quick Start Guide](https://docs.helm.sh/using_helm/#quickstart-guide) can be used.
* You must have the `helm` client installed on your local machine.
* You must have `Tiller` running on the Kubernetes cluster.

