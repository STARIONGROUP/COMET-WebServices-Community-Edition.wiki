## Deployment

The easiest way to deploy the CDP4 Services Community Edition is to make use of Docker. The [[RHEA Group|https://www.rheagroup.com]] maintains multiple docker images on [[Docker Hub|https://hub.docker.com/u/rheagroup/]]. Two docker images are required:

  * [[CDP4 Database Community Edition|https://hub.docker.com/r/rheagroup/cdp4-database-community-edition/]]
  * [[CDP4 Services Community Edition|https://hub.docker.com/r/rheagroup/cdp4-services-community-edition/]]

Perform the following steps to deploy:

1. `docker network create cdp4`
2. `docker pull rheagroup/cdp4-database-community-edition:1.0.0`
3. `docker run -p 5432:5432 -it -d --name cdp4-database-community-edition --net cdp4 cdp4-database-community-edition:1.0.0`


## Docker File

The Dockerfile files for the CDP4 Services Community Edition are available in a dedicated [Github repository](https://github.com/RHEAGROUP/CDP4-Docker). 