As for the [[LDAP Authentication]], the Enterprise Edition of the WebServices provides OpenID Connect Authentication supports. This support delegates authentication to an external Authentication provider, but still requires to have Person managed inside CDP4-COMET. It offloads password management to the external Authentication provider.

Here is an example of a configuration of Keycloak, that could be used as authentication provider, inside a Docker environment.

# Start Keycloak
`
docker run -p 8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.1.2 start-dev
`

When Keycloak is ready, log in to the Admin console (http://localhost:8080) and create a _Realm_ 'CDP4COMET'

# Create a Realm Client

Create an _Open ID Connect_ client 'cdp4-comet-server', using the following configuration file

cdp4-comet-server.json
```
{
  "clientId": "cdp4-comet-server",
  "name": "cdp4-comet-server",
  "description": "",
  "rootUrl": "",
  "adminUrl": "",
  "baseUrl": "",
  "surrogateAuthRequired": false,
  "enabled": true,
  "alwaysDisplayInConsole": false,
  "clientAuthenticatorType": "client-secret",
  "redirectUris": [
    "http://localhost:50000/callback",
    "http://127.0.0.1/"
  ],
  "webOrigins": [
    ""
  ],
  "notBefore": 0,
  "bearerOnly": false,
  "consentRequired": false,
  "standardFlowEnabled": true,
  "implicitFlowEnabled": false,
  "directAccessGrantsEnabled": false,
  "serviceAccountsEnabled": false,
  "publicClient": true,
  "frontchannelLogout": true,
  "protocol": "openid-connect",
  "attributes": {
    "client.secret.creation.time": "1739270391",
    "client.introspection.response.allow.jwt.claim.enabled": "false",
    "login_theme": "keycloak.v2",
    "frontchannel.logout.session.required": "true",
    "oauth2.device.authorization.grant.enabled": "false",
    "use.jwks.url": "false",
    "backchannel.logout.revoke.offline.tokens": "false",
    "use.refresh.tokens": "true",
    "realm_client": "false",
    "oidc.ciba.grant.enabled": "false",
    "client.use.lightweight.access.token.enabled": "false",
    "backchannel.logout.session.required": "true",
    "client_credentials.use_refresh_token": "false",
    "tls.client.certificate.bound.access.tokens": "false",
    "require.pushed.authorization.requests": "false",
    "acr.loa.map": "{}",
    "display.on.consent.screen": "false",
    "token.response.type.bearer.lower-case": "false"
  },
  "authenticationFlowBindingOverrides": {},
  "fullScopeAllowed": true,
  "nodeReRegistrationTimeout": -1,
  "defaultClientScopes": [
    "web-origins",
    "acr",
    "roles",
    "profile",
    "basic",
    "email"
  ],
  "optionalClientScopes": [
    "address",
    "phone",
    "offline_access",
    "organization",
    "microprofile-jwt"
  ],
  "access": {
    "view": true,
    "configure": true,
    "manage": true
  }
}
```

Users can be created inside Keycloak.

# Configure CDP4-WebServices

Configure the "Authentication" configuration of the _appsettings.json_ file or via docker environment variable as following:

```
  "Authentication": {
    "Basic": {
      "IsEnabled": false
    },
    "LocalJwtBearer": {
      "IsEnabled": false
    },
    "ExternalJwtBearer": {
      "IsEnabled": true,
      "ValidIssuer": "http://localhost:8080/realms/CDP4COMET",
      "ValidAudience": "account",
      "Authority": "http://localhost:8080/realms/CDP4COMET",
      "IdentifierClaimName": "preferred_username",
      "PersonIdentifierPropertyKind": "ShortName",
      "ClientId": "cdp4-comet-server"
    }
  }
```