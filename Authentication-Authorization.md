# Authentication and Authorization

The CDP4 makes use of a Role Based Access Control. A `Person`, which is the type used to describe a user on the CDP4, is assigned a `Role` that permits the user to acess data based on the `Permissions` that are associated to this Role. The CDP4 Database is used to store and retrieve the known users as well as the different kinds of Roles that exist in the system. Authorization is fully managed by the CDP4 itself. Authentication however can be offloaded to a different system.

> Authentication and Authorization are not the same. Authentication is a mechanism used to determine the identity of a user, many times based on a secret (e.g. a password). Authorization is a mechanism used to determine what a user is allowed to do. Usualy a user is first authenticated after which the authorization is determined.

The CDP4 Web Services makes use of Basic Authentication and Cookie-Based Authentication. 

# Authentication Plugin Architecture

The CDP4 provides a plugin mechanism to enable different means of **authentication**. Currently support for 2 systems is supported: CDP4 Authentication and LDAP Authentication.

## CDP4 Database Authentication

> More information coming soon

## LDAP Authentication

> LDAP Authentication is only available with the [[Enterprise Edition|CDP4-Web-Services-Enterprise-Edition]].