# Authorization / Identity Service Design

The authorization and identity service has been designed to achieve separation between the three main components:
* Command line interface
* HTTP and database functionality
* Authorization and identity interface

## Command Line Interface
The command line interface has been designed to be the primary interface for developers to interact with the authorization and identity service. This is used to start or [configure](https://github.com/AllanKerr/Express/wiki/Authorization-Command-Line-Interface) the service.

* **[Command Line Interface Design](https://github.com/AllanKerr/Express/wiki/Authorization-Command-Line-Interface-Design)**

## Application and Database Functionality
The authorization service is designed as a CRUD application. To provide a base to build the application on, the core functionality required for a CRUD application was designed separately from the authorization service. This core functionality includes adding, listening, and serving HTTP requests, connecting to databases and creating database schemas. This design allows for the core functionality to be re-used in other CRUD applications.

* **[Application and Database Design](https://github.com/AllanKerr/Express/wiki/Authorization-Command-Line-Interface-Design)**

## Authorization and Identity Interface