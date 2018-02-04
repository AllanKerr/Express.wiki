The authorization service provides an OAuth2 implementation built using the [Fosite](https://github.com/ory/fosite) library. To accomplish this, it provides an HTTP interface that maps to internal Fosite calls and a data store adapter to allow authorization and identity data to be persisted to the Cassandra database.

![Authorization Service UML Diagram](https://github.com/AllanKerr/Express/blob/master/docs/images/uml/auth-service.png)

## Entry

The authorization service is started using the command line interface's `host` command. This results in the creation of a new App and DataStore and passes them to the HTTPController's constructor.