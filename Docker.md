## Introduction

The [[Starion Group|https://www.stariongroup.eu]] maintains multiple docker images on [[Docker Hub|https://hub.docker.com/?namespace=stariongroup/]]. The following docker images are required:

  * [[CDP4-COMET Database Community Edition|https://hub.docker.com/r/stariongroup/cdp4-database-community-edition]]
  * [[CDP4-COMET Services Community Edition|https://hub.docker.com/r/stariongroup/comet-webservices-community-edition]]
  * [[CDP4-COMET Web Edition|https://hub.docker.com/r/stariongroup/comet-web-community-edition]]

The easiest way to deploy the CDP4-COMET Web Services Community Edition (inlcuding the CDP4-COMET database and CDP4-COMET web application) is to make use of Docker and  Docker Compose.

> Please specify the tagged version of the docker image to use and refrain from using the `latest` tag. Especially for the database container. Major versions of PostgreSQL are **not** binary compatible. Upgrading to a newer major version requires upgrading the data as well. This can be achieved using a logical dump and restore or using the `pg_upgrade` command.

> MAKE SURE TO SETUP A BACKUP STRATEGY that suits your enviroment

### Image registries, .NET runtime and security releases

The image of the CDP4-COMET Web Services is published on Docker Hub (`stariongroup/comet-webservices-community-edition`). Releases after 11.0.0-RC3 are published on the GitHub Container Registry as well (`ghcr.io/stariongroup/comet-webservices-community-edition`): both registries hold the same image, with the same digest. These releases carry a signed build provenance attestation, which proves that the image was built by the release workflow of the repository:

```
gh attestation verify oci://ghcr.io/stariongroup/comet-webservices-community-edition:x.y.z --owner STARIONGROUP
```

The tag `latest` is only moved by a release without a pre-release suffix: a release candidate (for example `11.0.0-RC4`) can only be pulled by its version.

The image contains the .NET runtime, so a .NET security fix reaches a deployment only through a new image. A new version of the CDP4-COMET Web Services is released for a .NET security release, even when nothing else changed. The [[release notes|https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/releases]] of these releases state the .NET runtime version and the base image of the release, and whether it contains a .NET security release. The running server logs its runtime at startup (`Runtime: .NET 10.0.16 on Alpine Linux v3.25 (linux-musl-x64)`). See [[Upgrade]] for how to move to a new image, and [[Dockerize]] for the release process.

## Docker Compose Deployment

The easiest way to deploy the CDP4-COMET backend (WebServices, Web application, Database, MessageBroker) is to make use of Docker-Compose. We provide multiple Docker Compose files for deployment:

  - [Deployment](../blob/master/docker-compose.yml): deployment to production, including PostgreSQL database, CDP4-COMET Application Server, RabbitMQ using volumes for storing data and logs. This compose file does not incldue a reverse proxy such as Nginx. Nginx (or other reverse proxy) should be installed to enable featuers such as SSL. The host machine can have Nginx installed and proxy  multiple docker-compose deployed CDP4-COMET servers.
  - [Deployment with Nginx](../blob/master/docker-compose-nginx.yml): deployment including PostgreSQL database, CDP4-COMET Application Server, RabbitMQ using volumes for storing data and logs. This compose file also includes an Nginx reverse proxy.
  - [Deployment with TLS to PostgreSQL](../blob/development/docker-compose-db-tls.yml): PostgreSQL that only accepts encrypted connections, and the CDP4-COMET Application Server connecting with `Backtier:SslMode` `VerifyFull` (from version 11.0.0). See [[TLS to PostgreSQL|TLS-PostgreSQL]] for how to create the certificates and start it.
  

> Make sure to tune your PostgreSQL database using the suggestions at [[PostgreSQL Tuning|PostgreSQL_Tuning]].

To deploy using docker compose make sure the docker engine and docker compose are installed on the host. Copy the [Deployment](../blob/master/docker-compose.yml) compose file and execute `docker compose`:

```
docker compose -f docker-compose.yml up -d
```

The [[configuration settings|Configuration]] stored in the `appsettings.json` file can be overwritten using Environment Variables in the compose file. Add an `environment` section to override a setting:

```
    environment:
      - Kestrel__Endpoints__Http__Url=http://localhost:5001
      - Midtier__UploadDirectory=uploads
```

Please note the double underscore notation to navigate to the nested configuration settings. In the example the port has been updated from `5000`to `5001` and the upload directory from `upload` to `uploads`.

> MAKE SURE TO SETUP A BACKUP STRATEGY that suits your enviroment

## Docker Compose Deployment - Air gapped system

In case you intend to run CDP4-COMET on an air gapped system you will have to load the docker images onto the air gapped system. This can be achieved using the [docker save](https://docs.docker.com/reference/cli/docker/image/save/) and [docker load](https://docs.docker.com/reference/cli/docker/image/load/) commands.

From a connected system execute the following commands to pull the images from docker hub and save them to a tar archive.

```
docker pull  stariongroup/cdp4-database-community-edition:4.2.0
docker pull  stariongroup/comet-webservices-community-edition:10.0.1
docker pull  stariongroup/comet-web-community-edition:web-7.0.0
docker save -o cdp4-database-community-edition.4.2.0.tar stariongroup/cdp4-database-community-edition:4.2.0
docker save -o comet-webservices-community-edition.10.0.1.tar stariongroup/comet-webservices-community-edition:10.0.1
docker save -o comet-web-community-edition.web-7.0.0.tar stariongroup/comet-web-community-edition:web-7.0.0
```

Transfer the tar archives to the air gapped system and execute the following commands to load the images from the tar archives.

```
docker load -i cdp4-database-community-edition.4.2.0.tar
docker load -i comet-webservices-community-edition.10.0.1.tar
docker load -i comet-web-community-edition.web-7.0.0.tar
```

Once the images have been loaded you can use `docker` or `docker compose` to run them

```
docker compose -f docker-compose.yml up -d
```

## Docker only Deployment (no Compose)

Perform the following steps to deploy using the docker command (in case you do not want to use )

```
docker network create cdp4-comet

docker pull stariongroup/cdp4-database-community-edition:4.2.0
// Please be sure to update the default postgres admin users password {mysecretpassword} in the statement below with your own preferred password. You need this password for example to connect to the database using PgAdmin.
docker run -p 5432:5432 -it -d --name cdp4-database-community-edition -e POSTGRES_PASSWORD={mysecretpassword} --net cdp4-comet stariongroup/cdp4-database-community-edition:4.2.0

docker pull stariongroup/comet-webservices-community-edition:10.0.1
docker run -p 5000:5000 -it -d --name cdp4-services-community-edition --net cdp4-comet stariongroup/comet-webservices-community-edition:10.0.1
```

Make use of Nginx or Apache to act as a reverse proxy using SSL. Forward port 443 to port 5000 and verify that the Web Services are running by navigating to https://your-host-name/SiteDirectory. The default username and password are `admin` and `pass`

