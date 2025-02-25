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

# Complete Docker Compose with Keycloak
```
version: '3.8'
services:
  
  comet_db:
    image: stariongroup/cdp4-database-community-edition:4.0.0
    container_name: comet-db
    shm_size: 2gb
    restart: always
    command: postgres -c max_locks_per_transaction=1024
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=pass
    hostname: comet-db
    networks:
      comet:
        aliases:
          - comet-db
    ports:
      - '5432:5432'
    expose:
      - '5432'
    volumes:
      - comet-db-data:/var/lib/postgresql/data
      - comet-db-logs:/logs
  
  comet_webservices:
    image: stariongroup/comet-webservices-community-edition:latest
    container_name: comet-webservices
    shm_size: 512m
    restart: always
    hostname: comet-webservices
    networks:
      comet:
        aliases:
          - comet-webservices
    depends_on:
      - comet_db
    ports:
      - "5000:5000"
    expose:
      - '5000'
    environment:
      - Authentication_Basic_IsEnabled=false
      - Authentication_LocalJwtBearer_IsEnabled=false
      - Authentication_ExternalJwtBearer_IsEnabled=true
      - Authentication_ExternalJwtBearer_ValidIssuer="http://keycloak:8080/realms/CDP4COMET"
      - Authentication_ExternalJwtBearer_ValidAudience="account"
      - Authentication_ExternalJwtBearer_Authority=""http://keycloak:8080/realms/CDP4COMET"
      - Authentication_ExternalJwtBearer_IdentifierClaimName="preferred_username"
      - Authentication_ExternalJwtBearer_PersonIdentifierPropertyKind="ShortName"
      - Authentication_ExternalJwtBearer_ClientId="cdp4-comet-server"

    volumes:
      - comet-ws-logs:/app/logs
      - comet-ws-storage:/app/storage
      - comet-ws-uplaod:/app/upload
      - ./CDP4ExternalAuthentication:/app/Authentication/CDP4ExternalAuthentication

  keycloak:
    image: quay.io/keycloak/keycloak:26.1.2
    container_name: keycloak
    hostname: keycloak
    networks:
      comet:
        aliases:
          - keycloak
    ports:
      - 8080:8080
    environment:
      - KC_BOOTSTRAP_ADMIN_USERNAME=admin
      - KC_BOOTSTRAP_ADMIN_PASSWORD=admin
    command: ["start-dev"]
  
  rabbitmq:
    image: "rabbitmq:3-management"
    container_name: rabbitmq
    restart: always
    ports:
      - 15672:15672
    networks:
      - comet
    volumes:
      - 'rabbitmq_data:/data'

networks:
  comet:

volumes:
  comet-db-data:
  comet-db-logs:
  comet-ws-logs:
  comet-ws-storage:
  comet-ws-uplaod:
  rabbitmq_data:
```

The mounted ./CDP4ExternalAuthenticationvolume contains Enterprise Edition DLLs and the config.json file provided with the Enterprise Edition