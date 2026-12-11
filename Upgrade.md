# Upgrade

This page describes how to upgrade a CDP4-COMET deployment running with Docker Compose, as documented in [[Docker]]. The procedures assume the reference `docker-compose.yml` shipped with the [COMET-WebServices-Community-Edition](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition) repository, with the services `comet_db`, `comet_webservices` and `rabbitmq`, and the named volume `comet-db-data` holding the PostgreSQL data directory at `/var/lib/postgresql/data`.

Two upgrade scenarios are covered:

  - upgrading the **comet_webservices** container to a new release of CDP4-COMET
  - upgrading the **comet_db** container, including the case where the underlying PostgreSQL major version changes

> Always perform upgrades inside a maintenance window with users disconnected, and always take a fresh `pg_dumpall` backup before starting. The COMET Web Services apply schema migrations automatically on start-up, so once the new container has touched the database the upgrade is committed.

## Upgrading the comet_webservices container

Use this procedure for any release where the comet_db image stays on the same PostgreSQL major version (for example webservices `10.0.0` → `10.0.1`, both running on the `cdp4-database-community-edition:4.x` image family).

> A release that is made for a .NET security release is installed with this procedure as well. The .NET runtime is part of the image, so the fix is only applied by moving to the new image. The [[release notes|https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/releases]] state the .NET runtime version of a release and whether it contains a .NET security release; see [[Docker]].

  1. Create a backup:
     ```
     docker compose exec -T comet_db pg_dumpall -U postgres > comet-db-backup.sql
     ```
  1. Edit `docker-compose.yml` and bump the `comet_webservices` image tag, e.g. `stariongroup/comet-webservices-community-edition:10.0.1`.
  1. Pull and restart only the webservices service:
     ```
     docker compose pull comet_webservices
     docker compose up -d comet_webservices
     ```
  1. Tail the logs and confirm the service starts cleanly. Schema migrations run automatically on start-up:
     ```
     docker compose logs -f comet_webservices
     ```
  1. Verify the API is reachable at `http://your-host:5000/SiteDirectory` (or via your reverse proxy).

## Upgrading the comet_db container — same PostgreSQL major version

Patch and minor bumps of the comet_db image (for example PostgreSQL 16.4 → 16.6 inside `cdp4-database-community-edition:4.x.y`) are binary-compatible. The `comet-db-data` volume is reused as-is.

  1. Take a backup:
     ```
     docker compose exec -T comet_db pg_dumpall -U postgres > comet-db-backup.sql
     ```
  1. Stop the webservices to prevent writes during the swap:
     ```
     docker compose stop comet_webservices
     ```
  1. Edit `docker-compose.yml` and bump the `comet_db` image tag.
  1. Pull and restart the database, then bring the webservices back up:
     ```
     docker compose pull comet_db
     docker compose up -d comet_db
     docker compose start comet_webservices
     ```
  1. Verify with `http://your-host:5000/SiteDirectory`.

## Upgrading the comet_db container — major PostgreSQL version

A major PostgreSQL upgrade (for example 16.x → 18.x) changes the on-disk data file format, so the `comet-db-data` volume must be re-initialised by the new image. The procedure is a logical dump from the old container, replacement of the volume, and restore into the new container. The `cdp4-database-community-edition` image initialises a fresh volume with the COMET databases (`cdp4manage`, `cdp4server`, `cdp4serverrestore`) and the `cdp4` role already in place, so these are dropped before the restore so that the dump can recreate them cleanly.

  1. **Announce the maintenance window** and disconnect users.
  1. **Stop the webservices** so no further writes hit the database:
     ```
     docker compose stop comet_webservices
     ```
  1. **Take a logical backup** from the running comet_db container:
     ```
     docker compose exec -T comet_db pg_dumpall -U postgres > comet-db-backup.sql
     ```
     Verify the dump file is non-empty and the tail ends with `-- PostgreSQL database cluster dump complete`.
  1. **Stop and remove the old comet_db container**, keeping the dump file safe:
     ```
     docker compose stop comet_db
     docker compose rm -f comet_db
     ```
  1. **Rename the old PGDATA volume** so the new image can start with a fresh data directory while the old data remains as a safety net. Use `docker volume ls` to confirm the project-prefixed name (typically `<project>_comet-db-data`):
     ```
     docker volume ls
     docker volume create <project>_comet-db-data_pg16
     docker run --rm -v <project>_comet-db-data:/from -v <project>_comet-db-data_pg16:/to alpine sh -c "cp -a /from/. /to/"
     docker volume rm <project>_comet-db-data
     ```
  1. **Bump the comet_db image tag** in `docker-compose.yml` to the new major version, e.g. `stariongroup/cdp4-database-community-edition:5.0.0`.
  1. **Start the new comet_db** with an empty volume so it initialises cleanly:
     ```
     docker compose up -d comet_db
     ```
     Wait for `database system is ready to accept connections` in the logs:
     ```
     docker compose logs -f comet_db
     ```
  1. **Drop the pre-created COMET objects** so the dump can recreate them cleanly. Databases must be dropped before the role, since the `cdp4` role owns them:
     ```
     docker compose exec -T comet_db psql -U postgres -d postgres -c "DROP DATABASE IF EXISTS cdp4server WITH (FORCE);"
     docker compose exec -T comet_db psql -U postgres -d postgres -c "DROP DATABASE IF EXISTS cdp4manage WITH (FORCE);"
     docker compose exec -T comet_db psql -U postgres -d postgres -c "DROP DATABASE IF EXISTS cdp4serverrestore WITH (FORCE);"
     docker compose exec -T comet_db psql -U postgres -d postgres -c "DROP ROLE IF EXISTS cdp4;"
     ```
  1. **Restore the dump** into the new container:
     ```
     docker compose exec -T comet_db psql -U postgres < comet-db-backup.sql
     ```
  1. **Start the webservices**. Any schema deltas required by the new webservices version are applied automatically on start-up:
     ```
     docker compose up -d comet_webservices
     ```
  1. **Verify** by logging in at `http://your-host:5000/SiteDirectory` with your configured admin credentials and spot-checking an EngineeringModel.
  1. **Retain `comet-db-backup.sql` and the `<project>_comet-db-data_pg16` volume** for at least one full backup cycle before deleting them.

> Re-tune the new PostgreSQL version following [[PostgreSQL Tuning|PostgreSQL_Tuning]] — defaults and recommended settings can change between major versions. The `command: postgres -c max_locks_per_transaction=1024` and `shm_size: 2gb` settings on the comet_db service should be carried over to the new image.
