## Gateway Controller

The gateway controller provides the command line interface for developers to deploy, update and tear down their application containers. This controller is responsible for automatically reconfiguring the gateway giving developers the ability to rapidly deploy and update applications without the need to create or maintain configuration files.

The automatic configuration of these four components is handled through four operations that developers can perform on the gateway controller.

### 1. Deploy
Deploys a new application container in the form of a [Docker Image](https://docs.docker.com/get-started/part2/). This is used by developers to instantly deploy their application containers and results in the automatic configuration and creation of all four deployment components mentioned above.

* **[Deploy Command Design](Controller-Design-CMD-Deploy)**

### 2. List
Lists the application containers deployed using the `deploy` operation. This can be used by developers to view the applications that have been deployed to the system.

* **[List Command Design](Controller-Design-CMD-List)**

### 3. Update
Updates a specified application container found using the `list` operation. This allows for developers to deploy new versions of their application containers with zero downtime.

* **[Update Command Design](Controller-Design-CMD-Update)**

### 4. Teardown
Teardown a deployed application container found using the `list` operation. This is used by developers to remove application containers that were previously deployed.

* **[Teardown Command Design](Controller-Design-CMD-Teardown)**
