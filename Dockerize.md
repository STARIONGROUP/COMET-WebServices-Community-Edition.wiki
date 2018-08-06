# Introduction

The CDP4 Webservices and database are available as Docker images. This page describes how to create the Docker images. To deploy these images refer to the [[Docker]] page. For complete documentation on Docker itself, please refer to the [official docs](https://docs.docker.com/)

> These docs are written for developers that have access to the RHEA Group account on Docker Hub. However, if you don't have such an account you can still use these steps to build, tag and push to your own private docker repository.

# Web Services Image

Once the CDP4 Web Services have been [[Built|Build]] execute the docker command from the root directory to create a new image. This directory contains the *DockerFile*. This image can be pushed to a [private repository](https://www.sonatype.com/nexus-repository-oss) or a public one such as [Docker Hub](https://hub.docker.com/u/rheagroup/).

> Use the Docker CLI to execute the following commands

```
docker build -t cdp4-services-community-edition:1.0.6 .
``` 

Deploy the image locally and execute the [[Integration Test Suite]]. Only when all the tests pass should you tag and push the new release to Docker Hub.

```
docker tag cdp4-services-community-edition:1.0.6 rheagroup/cdp4-services-community-edition:1.0.6
docker push rheagroup/cdp4-services-community-edition:1.0.6
```

# Production Database Image

> More information coming soon

# Test Database Image

> More information coming soon