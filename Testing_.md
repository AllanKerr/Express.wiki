

## 11. Environmental Needs
### 11.1 Hardware Needs
Four physical or virtual machines with identical hardware specifications are required to run the Kubernetes cluster. Each machine must have a minimum of 2 GB of memory and the following minimum CPU requirements.
1. 2 AWS vCPU
1. 2 GCP Core
1. 2 Azure vCore
1. 2 Hyperthread on a bare-metal Intel processor with Hyperthreading

A single physical or virtual test machine is required to run the tests and interface with the Kubernetes cluster. It is recommended that the machine's CPU is at minimum an Intel Core i5-3330 or equivalent.

The test machine must be able to communicate with the four physical machines over a public or private network using HTTP. The connection much have a maximum latency of 200 ms when not under load. For this reason, it is recommended that all machines are on the same continent.

### 11.2 Software Needs
The four machines must meet the following software requirements.
1. **Kubernetes cluster.** A Kubernetes cluster running version 1.8.5 must be deployed on the machines. [Documentation on setting up a Kubernetes cluster can be found here.](https://kubernetes.io/docs/setup/pick-right-solution/)
1. **Helm.** The [Helm server](https://github.com/kubernetes/helm) must be initialized on the Kubernetes cluster using the `helm init` command after installing the Helm client and `kubectl` on the single test machine.

The single test machine must meet the following software requirements.
1. **kubectl.** `kubectl` must be installed to interface with the Kubernetes cluster. [Documentation on setting up kubectl can be found here.](https://kubernetes.io/docs/tasks/tools/install-kubectl/) The `kubectl config` must be configured to access the deployed Kubernetes cluster.
1. **Helm.** The Helm client must be installed. [Documentation on setting up the Helm client can be found here.](https://docs.helm.sh/using_helm/#installing-helm)
1. **Python 3.0.**
1. **Bash.**

### 11.3 Description of Actual Testing Environment

For executing the tests, Kubernetes Engine on the Google Cloud Platform will be utilized. The node pool will be setup in the `us-central1-a` zone with autoscaling disabled. Four Compute Engine VM instances with 2 vCPU cores and 4 GB of memory will be utilized. The cluster will be setup to use Kubernetes v1.8.5.

To execute the tests on the Kubernetes cluster, a Mid 2014 13-inch MacBook Pro running macOS Sierra Version 10.12.6 with 16 GB of memory and a 3 GHz Intel Core i7 processor will be utilized. The University of Saskatchewan's wireless network will be used to perform the tests.

## 12. Responsibilities
Allan Kerr will be responsible for managing, designing, preparing and executing the tests. All test items are provided as part of the Express project and the open source projects it utilizes. Environmental needs will be satisfied with hardware provided by Allan Kerr and machines provisioned using the Google Cloud Platform.

## 13. Staffing and Training
Testing will be performed by Allan Kerr; however, the tests can be performed by anyone. Knowledge in the following areas is required to perform the tests.
* **Express.** Knowledge of how to use the Express project is assumed. Understanding the following documentation is sufficient.
    * [Authorization / Identity Service Documentation](Authorization-Docs-Service)
    * [Express Controller Documentation](Controller-Docs-Gateway)
* **Environment.** A basic understanding of Kubernetes and Helm is assumed for purposes of setting up the test environment.
    * [Kubernetes Documentation](https://kubernetes.io/docs/home/)
    * [Helm Documentation](https://docs.helm.sh/)
* **Test Driver.** A basic understanding of Python and Locust is assumed for running the tests.
    * [Locust Documentation](https://docs.locust.io/en/latest/)
 
## 14. Schedule
Testing will be completed by February 18, 2018. Testing may continue beyond this date; however, further testing will be performed on **Express v1.0.0-alpha.2** containing changes made to **Express v1.0.0-alpha.1** as a result of the tests.
