# Configuration
## Development
No configuration is required for developing an API to be deployed using Express. 
## Production
For production, a confidential system secret, client identifier, and client secret should be provided. This can be done by modifying the  [Express Helm values.yaml](https://github.com/AllanKerr/Express/blob/master/express/values.yaml).
```
authorization:
  config:
    # The secret key used for hashing
    system_secret: 4683F9F226766DF9165B51B56988F749

    # The OAuth2 client identifier and secret used for the login and register endpoints
    client_id: admin
    client_secret: demo-password
```

## Default Client
The default client specified in the configuration is **not automatically created** by the authorization service. The developer is responsible for creating this client using the [`client create`](Authorization-Docs-CLI#1-create-client) command.