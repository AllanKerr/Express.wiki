Express is a project that can be installed on a Kubernetes cluster. It automatically provides developers with the following items for deployed APIs:
* Automatic horizontal scaling
* Load balancing
* Authorization
* Identity manager

This is accomplished through two main components: the Express services that run on the cluster and the Express Controller which provides the command line interface.

## Architecture Overview
![Architecture Overview](https://github.com/AllanKerr/Express/blob/master/docs/images/overview.png)

Public requests to the system come in through the load balancer. NGINX is used for load balancer with a round-robin load balancing policy. When Express is first installed on a Kubernetes cluster, the only endpoints that are publicly exposed are for the Authorization and Identity service.
* [Authorization and Identity Service Endpoints](https://github.com/AllanKerr/Express/wiki/Authorization-Docs-HTTP)