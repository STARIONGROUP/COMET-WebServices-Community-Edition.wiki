As for the [[LDAP Authentication]], the Enterprise Edition of the WebServices provides OpenID Connect Authentication supports. This support delegates authentication to an external Authentication provider, but still requires to have Person managed inside CDP4-COMET. It offloads password management to the external Authentication provider.

Here is an example of a configuration of Keycloak, that could be used as authentication provider, inside a Docker environment.

# Start Keycloak
