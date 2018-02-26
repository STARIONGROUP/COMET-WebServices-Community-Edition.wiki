> DISCLAIMER: THESE INSTRUCTIONS ARE A WORK IN PROGRESS.

# openSUSE Installation Guide

The CDP4 Server, a combination of the CDP4 Web Services and the CDP4 Database, can be deployed on Ubuntu. The following Ubuntu versions have been tested and are therefore supported:

  - openSuse Leap 42.3

Other versions may work as well. If you have successfully deployed the CDP4 Web Services on another version of openSUSE, or other OS, feel free to update this page.

> These installation instructions are the same for all supported versions of openSUSE, unless specified otherwise.

The following high-level steps need to be executed to install a CDP4 Server

* install ssh, wget and unzip
* install PostgreSQL 9.6
* install mono
* install nginx
* initialize the PostgreSQL 9.6 cluster
* deploy the CDP4 WebServices
* Configure nginx

One openSUSE box can host multiple CDP4 Servers. Make use of nginx to act as reverse proxy to route http(s) trafic to the correct instance of the CDP4 Web Services.

## SSH, wget and unzip

Make sure that `SSH` is installed so the configiration of the box does not need to be done on the console of the box itself, but via [[putty|https://www.putty.org/]]. Install `wget` to import the PostgreSQL repository signing key and dowload the CDP4 Web Services package. Install `unzip` the unzip the CDP4 Web Services pacakge.

> These tools are typically installed as part of the openSUSE installation and may already be installed on your system.

```
cdp4@openSUSE:~$ sudo zypper install openssh wget unzip
```

## PostgreSQL 9.6

The CDP4 Database requires **PostgreSQL 9.6**, other versions are not supported. To make sure this version is installed it is necessary to use the PostgreSQL community repository to the configuration files.

```
cdp4@openSUSE:~$ sudo zypper addrepo https://download.opensuse.org/repositories/server:database:postgresql/openSUSE_Leap_42.3/server:database:postgresql.repo
cdp4@openSUSE:~$ sudo zypper refresh
```

Install PostgreSQL server and client package as well as the contributions package

```
cdp4@openSUSE:~$ sudo zypper install postgresql96-server postgresql96 postgresql96-contrib
```

