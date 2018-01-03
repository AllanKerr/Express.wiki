# Command Line Interface Design

The command line interface is designed to be the entry point into the authorization / identity service.

## Configuration

### Sharing
Because the service may be started with many different commands, the command line interface has been designed to also initialize the service's configuration. This design decision allows for the configuration to be initialized and provided to the command that is executed. This increases evolvability by ensuring that the same configuration is used for all commands even as the configuration changes.

### Security
Because the configuration contains secure credentials that should not be present in the source code, configuration initialization was designed to use environment variables. This design decision allows credentials to be stored in secure [Kubernetes secrets](https://kubernetes.io/docs/concepts/configuration/secret/).