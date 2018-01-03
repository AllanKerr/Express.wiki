# Command Line Interface Design

The command line interface is designed to be the entry point into the authorization / identity service.

## Configuration

### Sharing
Because the service may be started with many different commands, the command line interface has been designed to also initialize the service's configuration. This design decision allows for the configuration to be initialized and provided to the command that is executed. This increases evolvability by ensuring that the same configuration is used for all commands even as the configuration changes.

### Security
Because the configuration contains secure credentials that should not be present in the source code, configuration initialization was designed to use environment variables. This design decision allows credentials to be stored in secure [Kubernetes secrets](https://kubernetes.io/docs/concepts/configuration/secret/).

## Command Model
All commands are provided with the service configuration when they are executed. This design gives all commands the ability to establish a database connection. Because the majority of the commands are based around performing a simple CRUD operation on the datastore, most commands follow the same design:
1. Create a datastore session from the configuration.
2. Create a datastore adapter to provide common operations.
3. Perform the CRUD operation using the adapter.
4. Return the result.

## Commands
Commands are designed to have an argument parsing function to handle the [Cobra command](https://github.com/spf13/cobra) which then passes the arguments to the command's implementation. This separation allows for improved testability.

### 1. [Host Command](https://github.com/AllanKerr/Express/blob/master/containers/authorization/app/cmd/host.go)
The host command is the only command that doesn't follow the standardized command model. This design decision was made because the host command is a special command designed to start the service. This command is designed to never return because it initializes the service and listens indefinitely for requests.

### 2. [Create Client](https://github.com/AllanKerr/Express/blob/master/containers/authorization/app/cmd/client_create.go)
This command is designed to follow the standardized command model by performing a simple create operation to create a new OAuth2 client.

### 3. [Add Client Scope](https://github.com/AllanKerr/Express/blob/master/containers/authorization/app/cmd/client_scope_add.go)
This command is designed to follow the standardized command model by performing a simple update operation to add a new scope to an existing OAuth2 client.

### 4. [Add User Scope](https://github.com/AllanKerr/Express/blob/master/containers/authorization/app/cmd/user_scope_add.go)
This command is designed to follow the standardized command model by performing a simple update operation to add a new scope to an existing user client.