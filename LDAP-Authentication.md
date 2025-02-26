# LDAP Authentication

The CDP4-COMET Enterprise Edition provides support for _LDAP Authentication_. The LDAP authentication plugin delegates authentication to an LDAP server. 

In order to configure your own LDAP server as well as the CDP4-COMET Webservices, please follow the instructions below. We recommend hosting the CDP4-COMET Webservices using the provided Docker containers.

> It is important to note that the users still need to be created in the CDP4-COMET server as well, since the CDP4-COMET Webservices take care of the authorization. In the exanple below, the CDP4-COMET username (also known as Person.Shortname) shall be equal to the LDAP uid. LDAP configurations may vary since multiple LDAP identifiers may be used to support authentication (i.e. `userId`, etc.)

# Create Docker image
 ```
 docker run --name openldap -p 389:389 -p 636:636 \
  -e LDAP_ORGANISATION="Starion Group" \
  -e LDAP_DOMAIN="stariongroup.eu"\
  -e LDAP_ADMIN_PASSWORD="adminpass" \
  -d osixia/openldap:1.5.0
 ```

# Create LDIF files 

base.ldif
```
dn: ou=people,dc=stariongroup,dc=eu
objectClass: top
objectClass: organizationalUnit
ou: people
```

users.ldif
```
dn: uid=user01,ou=people,dc=stariongroup,dc=eu
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: User One
sn: One
uid: user01
mail: user01@stariongroup.eu
userPassword: {SSHA}6Z4cKo6MPWozcBJ/PW1qVwDbaYU7CA29

dn: uid=user02,ou=people,dc=stariongroup,dc=eu
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: User Two
sn: Two
uid: user02
mail: user02@stariongroup.eu
userPassword: {SSHA}sYjrNk2qc9UUyCwogJE7uA2S2yHriGCN
```

> Please not that the username in CDP4-COMET (also reffered to as Person.Shortname) must be equal to the LDAP uid. In this example the password (hashed using the SHA algorithm) is equal to the username (i.e. username = user01, password = user01)

# Apply LDIF files

 _ldapadd -x -H ldap://localhost -D "cn=admin,dc=stariongroup,dc=eu" -w adminpass -f base.ldif_

 _ldapadd -x -H ldap://localhost -D "cn=admin,dc=stariongroup,dc=eu" -w adminpass -f users.ldif_

# Test authentication 

The command _ldapwhoami -x -H ldap://localhost -D "uid=user01,ou=people,dc=stariongroup,dc=eu" -w user01_ should reply _dn:uid=user01,ou=people,dc=stariongroup,dc=eu_

# LDAP Authentication plugin config content

config.json
```
{
	"AuthenticatorConnectorProperties": 
    [{
      "Rank": 20,
      "IsEnabled": true,
      "Name": "LDAP Server 1",    
      "Description": "Provides authentication against an LDAP.",
      "LdapConnectorProperties": {
            "Host": "localhost",
            "Port": 389,
            "BaseDN": "dc=stariongroup,dc=eu",
            "BindUser": "cn=admin,dc=stariongroup,dc=eu",
            "BindPassword": "adminpass",
            "OrganizationalUnit": "ou=people,dc=stariongroup,dc=eu",
            "UsernameAttribute": "uid",
            "PasswordAttribute": "userPassword",
            "ConnectionTestTimeOut": 1,
            "AuthenticationTimeOut": 60
        }
    }]
}
```

# Complete Docker Compose with LDAP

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
    image: stariongroup/comet-webservices-community-edition:9.0.0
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
    volumes:
      - comet-ws-logs:/app/logs
      - comet-ws-storage:/app/storage
      - comet-ws-uplaod:/app/upload
      - ./CDP4LdapAuthentication:/app/Authentication/CDP4LdapAuthentication

  ldap:
    image: osixia/openldap:1.5.0
    container_name: ldap
    hostname: ldap
    networks:
      comet:
        aliases:
          - ldap
    ports:
      - 389:389
      - 636:636
    environment:
      - LDAP_ORGANISATION=Starion Group
      - LDAP_DOMAIN=stariongroup.eu
      - LDAP_ADMIN_PASSWORD=adminpass
      - LDAP_ADMIN_USERNAME=admin
  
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

The mounted _./CDP4LdapAuthentication_ volume contains Enterprise Edition DLLs and the _config.json_ file as detailed previously

