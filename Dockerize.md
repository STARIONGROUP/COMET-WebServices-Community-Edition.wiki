# Introduction

The CDP4-COMET Webservices and database are available as Docker images. This page describes how to create the Docker images. To deploy these images refer to the [[Docker]] page. For complete documentation on Docker itself, please refer to the [official docs](https://docs.docker.com/)

> These docs are written for developers that have access to the RHEA Group account on Docker Hub. However, if you don't have such an account you can still use these steps to build, tag and push to your own private docker repository.

# Release Script

The repository contains a `release.bat` file intended for pushing new containers to DockerHub and the release candidate registry on Github (https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition/packages/265915).

**NOTE**: In order to push the images to the registry you have to login by running `docker login` command and providing your DockerHub credentials for full releases and Github for Release Candidate releases ([How-To Authenticate](https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-docker-for-use-with-github-packages#authenticating-to-github-packages)). Owner privileges on the registry are required.

Usage for full releases:

```cmd
release.bat [version] [dry]
```

- **version** (required) - the version tag of the images. Should be in the form `x.y.z`.
- **dry** (optional) - specify the word `dry` to make a dry-run of just building the images without pushing to the registry.

Usage for release candidate releases:

```cmd
release-rc.bat [version] [dry]
```

- **version** (required) - the version tag of the images. Should be in the form `x.y.z-rc#` the `#` should be the next incremented release candidate of that version.
- **dry** (optional) - specify the word `dry` to make a dry-run of just building the images without pushing to the registry.

After creating the **dry** version, please test the newly created docker image on your local computer.

# Building Web Services Image Manually (instead of release.bat)

Once the CDP4-COMET Web Services have been [[Built|Build]] execute the docker command from the root directory to create a new image. This directory contains the *DockerFile*.

> Use the Docker CLI to execute the docker commands

This image can be pushed to a [private repository](https://www.sonatype.com/nexus-repository-oss) or a public one such as [Docker Hub](https://hub.docker.com/u/rheagroup/).

> Make sure to update the version number to the version of the CDP4WebServer project

```
docker build -t cdp4-services-community-edition:x.y.z .
```

Deploy and test the CDP4 Web Services locally prior to tagging and pushing them to Docker Hub.

> The services now need a running CDP4 Database due to the implementation of a migration engine. If the database cannot be accessed the CDP4 Services stop running immediately.

```
docker run -p 5432:5432 -it -d --name cdp4-database-community-edition --net cdp4 cdp4-database-community-edition:2.0.0
docker run -p 5000:5000 -it -d --name cdp4-services-community-edition --net cdp4 cdp4-services-community-edition:x.y.z
```

Tag and Push the CDP4-COMET Web Services to Docker Hub

```
docker tag cdp4-services-community-edition:x.y.z rheagroup/cdp4-services-community-edition:x.y.z
docker push rheagroup/cdp4-services-community-edition:x.y.z
```