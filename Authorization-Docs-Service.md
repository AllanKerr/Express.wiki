# Authorization / Identity Service Documentation
The authorization and identity service provides the services for creating and authorizing accounts. This is done using OAuth2 for authorization along with additional login and registration endpoints for managing user identity.

## Command Line Interface
The authorization and identity service provides a command line interface for operations that only administrators can perform. This includes creating new OAuth2 clients, adding scopes to OAuth2 clients and adding scopes to user profiles.

* **[Documentation](Authorization-Docs-CLI)**

## HTTP Interface
The authorization and identity service provides an HTTP interface for obtaining, revoking and verifying access tokens and creating and signing in to user accounts. These endpoints are exposed to the public and accessible at `/oauth2/*`.

* **[Documentation](Authorization-Docs-HTTP)**
