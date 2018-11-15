## Deployment

The easiest way to deploy the CDP4 Services Community Edition is to make use of Docker. The [[RHEA Group|https://www.rheagroup.com]] maintains multiple docker images on [[Docker Hub|https://hub.docker.com/u/rheagroup/]]. Two docker images are required:

  * [[CDP4 Database Community Edition|https://hub.docker.com/r/rheagroup/cdp4-database-community-edition/]]
  * [[CDP4 Services Community Edition|https://hub.docker.com/r/rheagroup/cdp4-services-community-edition/]]

Perform the following steps to deploy:

```
docker network create cdp4

docker pull rheagroup/cdp4-database-community-edition:1.2.0
docker run -p 5432:5432 -it -d --name cdp4-database-community-edition --net cdp4 rheagroup/cdp4-database-community-edition:1.2.0

docker pull rheagroup/cdp4-services-community-edition:1.0.3
docker run -p 5000:5000 -it -d --name cdp4-services-community-edition --net cdp4 rheagroup/cdp4-services-community-edition:1.0.3
```

Make use of Nginx or Apache to act as a reverse proxy using SSL. Forward port 443 to port 5000 and verify that the Web Services are running by navigating to https://your-host-name/SiteDirectory. The default username and password are `admin` and `pass`

## Docker File

The Dockerfile files for the CDP4 Services Community Edition are available in a dedicated [Github repository](https://github.com/RHEAGROUP/CDP4-Docker).