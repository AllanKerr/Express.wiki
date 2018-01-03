# Express
Express is a project to designed to allow developers to rapidly develop, deploy, and update scalable APIs without the need to devote time towards configuration, authorization and user identity.

## Authorization / Identity Service
One of the most common requirements for an API is to provide a mechanism for protecting endpoints. The design decision was made to integrate an authorization and identity service to allow developers to quickly develop APIs without the need to develop their own solution. This allows developers to focus solely on developing their API.

### Documentation

* **[Authorization / Identity Service Documentation](Authorization-Docs-Service)**

### Design

* **[Authorization / Identity Service Design](Authorization-Design-Service)**

## Express Controller
The Express Controller provides the command line interface for developers to interact with the Express project. Developers can use this program to deploy, update, list and teardown their APIs. The Express Controller handles all configuration and is responsible for automatically setting up autoscaling, load balancing, exposing endpoints, and protecting endpoints.

### Documentation

* **[Express Controller Documentation](Controller-Docs-Gateway)**

### Design

* **[Express Controller Design](Controller-Design-Gateway)**
