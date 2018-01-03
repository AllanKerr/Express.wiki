# App and Database Design
The authorization and identity service is designed as a CRUD application. This design requires HTTP endpoints and a database for persistence. To facilitate this, a core package was developed to abstract over basic HTTP and database functionality.

## [App](https://github.com/AllanKerr/Express/blob/master/containers/authorization/app/core/app.go)
The first major component of the design is the app which is used to create a new CRUD application. The app is designed to prov

## [Data Store](https://github.com/AllanKerr/Express/blob/master/containers/authorization/app/core/datastore.go)
The second major component is the data store. The data store is designed as interface to allow CRUD applications to be created with different databases ranging from in-memory data stores to Cassandra or PostgreSQL databases. All data stores must support four operations:
* **CreateTable.** Create a single table in the data store.
* **CreateSchema.** Create a new schema in the data store.
* **GetSession.** Get the underlying database session to perform CRUD operations.
* **Close.** Close the database session when finished.

A session interface to provide additional abstraction over the underlying database may be added in the future to increase evolvability.

### [CQL Data Store](https://github.com/AllanKerr/Express/blob/master/containers/authorization/app/core/datastore_cql.go)
Only a single concrete implementation of the data store interface was designed. This was designed to provide a data store interface for interacting with a Cassandra database.

#### Keyspace
All Cassandra operations must be performed inside a [keyspace](https://docs.datastax.com/en/cql/3.1/cql/cql_reference/create_keyspace_r.html). Because of this, the CQL data store is designed to maintain a session within a keyspace rather than a reference to the cluster. When a new CQL data store is created, the specified keyspace is automatically created if it does not exist.

#### Schema Creation
Cassandra schema operations like creating new tables, keyspaces, or indexes often take longer than CRUD operations performed on data. To account for this, the CQL data store was designed to use a separate session for schema operations. When performing schema operations, a session with a longer timeout is created to ensure the operations are given sufficient time to complete.

#### Creation
Creating a new CQL data store requires connecting to the database's host. Because Cassandra instances take substantially longer to startup than a simple CRUD application, the Cassandra host may not be up when attempting to create a new data store. To account for this in the design, a retry constructor is used that polls the database on a consistent interval until the database connection can succeed. The design does not use exponential or linear backoff because the CRUD application must have access to the data store before it can be operational.


