# Upgrade

# COMET Services

After the COMET Server has been installed, it may be that new versions are [released](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/releases) and that an upgrade is required. Depending on your deployment, whether it is docker based or not the procedure is slightly different.

## Docker and Docker-Compose

  - Check whether your PostgreSQL setup is the latest supported version, currently this is version PostgreSQL version 16.x. Previous versions will still work, but we advise you to upgrade to the most recent version of PostgreSQL that CDP4-COMET supports.
  - Create a backup of your database using `pg_dumpall`; we hope you are doing this frequently
  - Update the Docker-Compose file by updating the tag of the `comet_webservices` docker image `stariongroup/comet-webservices-community-edition:10.x.y`
  - Restart the services using Docker-Compose

> Note: The COMET Web Services will make any required updates to the database (schema changes) when it starts.

## Windows IIS - Manual Installation

> More information coming soon

# PostgreSQL update

CDP4-COMET has been upgraded to support version 18.x of PostgreSQL. In case you are upgrading from a previous major release (9.x, 12.x, 16.x, 17.x, etc.) some extra work is required. The way that PostgreSQL stores the files on disk is incompatible between major versions. In case you want to upgrade between major versions there are 2 ways to achieve this:
  - logical upgrade using pg_dumpall and pg_restore
  - using the `pg_upgrade` command to update the files PostgreSQL stores on disk.
  - streaming replication between a primary and secondary PostgreSQL server.

Unless streaming replicaton is used, it is best to perform this by disabling the CDP4-COMET WebServices during a maintenance window to make sure there are no intermediate updates made on the server by your users.

## Docker and Docker-Compose

> More information coming soon