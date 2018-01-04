# Services

The `services` executable is offered to allow developers to deploy, list, update and teardown application containers using the Services project. This is offered as part of the `gateway-controller`.

## Building
The `services` executable can be built manually from the [`gateway-controller`](https://github.com/AllanKerr/Services/tree/master/gateway-controller) directory using the `make` command. Manual building requires `golang` to be installed on the system.

## Commands
The `services` executable offers four commands for automatically configuring the gateway to run application containers.

1. **[Deploy](Controller-Docs-CMD-Deploy)**
1. **[List](Controller-Docs-CMD-List)**
1. **[Update](Controller-Docs-CMD-Update)**
1. **[Teardown](Controller-Docs-CMD-Teardown)**

## Configuration
No configuration is required to deploy an application container using the Express project. However, to expose endpoints an endpoints configuration file must be provided. The file format and specification can be found below:

* **[Endpoints Configuration](Controller-Docs-Endpoints)**