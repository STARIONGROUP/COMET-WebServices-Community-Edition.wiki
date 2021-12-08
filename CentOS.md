> DISCLAIMER: THESE INSTRUCTIONS ARE OUT OF DATE AND NO LONGER MAINTAINED. OUR PREFERED OS IS UBUNTU.

# CentOS Installation Guide

The CDP4 Server, a combination of the CDP4 Web Services and the CDP4 Database, can be deployed on CentOS. The following CentOS versions have been tested and are therefore supported:

  - CentOS 7 x86-64 (1708)

Other versions may work as well. If you have successfully deployed the CDP4 Web Services on another version of CentOS, or other OS, feel free to update this page. Dedication installations instructions for [[Ubuntu]] and [[openSUSE]] are available as well. The pre-conditions for this installation recipe aer that Ubuntu is installed and that you have sudo rights.

The following high-level steps need to be executed to install a CDP4 Server

* install ssh, wget and unzip
* install PostgreSQL 9.6
* install mono
* install nginx
* initialize the PostgreSQL 9.6 cluster
* deploy the CDP4 WebServices
* Configure nginx

> These installation instructions are the same for all supported versions of Ubuntu, unless specified otherwise.

One Ubuntu box can host multiple CDP4 Servers. Make use of nginx to act as reverse proxy to route http(s) trafic to the correct instance of the CDP4 Web Services.

## SSH, wget and unzip

Make sure that `SSH` is installed so the configiration of the box does not need to be done on the console of the box itself, but via [[putty|https://www.putty.org/]]. Install `wget` to import the PostgreSQL repository signing key and dowload the CDP4 Web Services package. Install `unzip` the unzip the CDP4 Web Services pacakge.

```
cdp4@centos:~$ sudo yum install openssh wget unzip
```

## PostgreSQL 9.6

The CDP4 Database requires **PostgreSQL 9.6**, other versions are not supported.

Install the repository RPM:

```
cdp4@centos:~$ sudo yum install https://download.postgresql.org/pub/repos/yum/9.6/redhat/rhel-7-x86_64/pgdg-centos96-9.6-3.noarch.rpm
```

Install the client, server and contrib packages:

```
cdp4@centos:~$ sudo yum install postgresql96 postgresql96-server postgresql96-contrib
```

## Mono

[[Mono|http://www.mono-project.com/]] is an open source implementation of Microsoft's .NET Framework based on the ECMA standards for C# and the Common Language Runtime. The CDP4 Web Services are develop using C# and therefore need Mono to run on Linux. The installation instructions are taken from the Mono project [[download|http://www.mono-project.com/download/stable/#download-lin]] instructions.

Add the Mono repository to your system

```
cdp4@centos:~$ sudo rpm --import "http://keyserver.ubuntu.com/pks/lookup?op=get&search=0x3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF"
cdp4@centos:~$ sudo -i
root@centos:~$ curl https://download.mono-project.com/repo/centos7-stable.repo | tee /etc/yum.repos.d/mono-centos7-stable.repo
cdp4@centos:~$ exit
```

Install Mono complete

```
cdp4@centos:~$ sudo yum install mono-complete
```

## Nginx

Nginx is an HTTP and reverse proxy server. Multiple instances of the CDP4 Web Services can be deployed on one Ubuntu box. The `proxy_pass` derictive is used to route traffic intended for a specific hostname to be routed to the proper instance of the CDP4 Web Services. Nginx should also be used to wrap the CDP4 Services with SSL, use [[Lets's Encrypt|https://letsencrypt.org]] to get free trusted certificates.

Add Nginx Repository

```
cdp4@centos:~$ sudo yum install epel-release
```

Install Nginx

```
cdp4@centos:~$ sudo yum install nginx
```

## Initialize the CDP4 Database cluster

Initialize the database and enable automatic start

```
cdp4@centos:~$ sudo /usr/pgsql-9.6/bin/postgresql96-setup initdb
cdp4@centos:~$ sudo systemctl enable postgresql-9.6
```

Update the pg_hba.conf file located at `/var/lib/pgsql/9.6/data/pg_hba.conf` and the following line:

```
host    all             all             127.0.0.1/32            md5
```

Start PostgreSQL with the following command:

```
cdp4@centos:~$ sudo systemctl start postgresql-9.6
```

Download the `cdp4server.sql` file and initialize the CDP4 Database.

```
cdp4@centos:~$ wget https://raw.githubusercontent.com/RHEAGROUP/CDP4-Docker/master/cdp4-database-community-edition/cdp4server.sql
cdp4@centos:~$ sudo -i -u postgres psql -p 5432 < cdp4server.sql
cdp4@centos:~$ sudo -i -u postgres psql -p 5432  -d cdp4server --command="VACUUM FULL;"
```

> The PostgreSQL configuration for this cluster is located in `/var/lib/pgsql/9.6/data`. Please refer to the PostgreSQL [[documentation|https://www.postgresql.org/docs/9.6/static/runtime-config.html]] for further configuration of PostgreSQL.

### VACUUM

In order to keep the database fast and responsive, a frequent `VACUUM` is required. The CDP4 database keeps track of all changes made to the data in temporal history tables. These tables tend to become large and may slow the database down over time. A cronjob with the following `vacummdb` statements will keep the database clean:

> use `sudo crontab -e` to edit the crontab

```
0 0 * * 1-6 su postgres -c "vacuumdb -d cdp4server --analyze"
0 0 * * 7 su postgres -c "vacuumdb --full --analyze"
```

### Backups

It is advisable to create backups of the CDP4 Database. Backups can be stored anywhere on the filesystem, but we like to keep the files close to the installation. Create a `backup` in the installation directory of the CDP4 and place the downloadscript in this directory.

```
cdp4@centos:~$ sudo mkdir -p /opt/cdp4/backtier/backup
cdp4@centos:~$ wget https://raw.githubusercontent.com/RHEAGROUP/CDP4-WebServices-Community-Edition/master/scripts/cdp4-backup
cdp4@centos:~$ sudo mv cdp4-backup /opt/cdp4/backtier/backup/
cdp4@centos:~$ sudo chmod 700 /opt/cdp4/backtier/backup/cdp4-backup
cdp4@centos:~$ sudo chown -R postgres:postgres /opt/cdp4/backtier/backup
```

Add cronjob that runs the backup script using the crontab command: `sudo crontab -e`

```
0 19 * * 1-5 /opt/cdp4/backtier/backup/cdp4-backup
```

## deploy the CDP4 WebServices

The CDP4 Web Services can be deployed to the same linux box. The following table presents the settings that need to be taken into account.

| Setting    | Value     |
| ---------- | --------- |
| name       | cdp4      |
| location   | /opt/cdp4/midtier/nancyfx |
| linux user | cdp4_host |
| port       | 5000      |

Download the latest version of the CDP4 Web Services from Github. Visit the [[releases page|https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition/releases]] to get the copy the Url of the latest version.

```
cdp4@centos:~$ wget https://github.com/RHEAGROUP/CDP4-WebServices-Community-Edition/releases/download/4.0.0/CDP4WebServices-4.0.0.zip
```

Create the directory where the CDP4 Web Services will be deployed.

```
cdp4@centos:~$ sudo mkdir -p /opt/cdp4/midtier/nancyfx
```

Unzip the downloaded package to the installation directory:

```
cdp4@centos:~$ sudo unzip CDP4WebServices-4.0.0.zip -d /opt/cdp4/midtier/nancyfx/
```

Create a daemon user that will run the CDP4 Web services, and make this user the owner of the CDP4 Web Services installation directory.

```
cdp4@centos:~$ sudo useradd cdp4_host -r
cdp4@centos:~$ sudo chown -R cdp4_host:cdp4_host /opt/cdp4/midtier
```

The configuration file, called `config.json`, needs to be updated to reflect the settings chosen for the database.

```
cdp4@centos:~$ sudo sed -i 's/HOSTNAMEOFTHEDATABASE/127.0.0.1/g' /opt/cdp4/midtier/nancyfx/config.json
cdp4@centos:~$ sudo sed -i 's/POSTGRESPORT/5432/g' /opt/cdp4/midtier/nancyfx/config.json
```

Download the initscript and move it to the `/etc/init.d` folder:

```
cdp4@centos:~$ wget https://raw.githubusercontent.com/RHEAGROUP/CDP4-WebServices-Community-Edition/master/scripts/cdp4-web-services
```

The file contains 2 variables that should be updated to reflect the configuration of the current server setup.

| name     | value |
| -------- | ----- |
| CDP4_DIR | /opt/cdp4/midtier/nancyfx |
| CDP4_USR | cdp4_host |

The init script needs to be updated to reflect the installation of the CDP4 Web Services:

```
cdp4@centos:~$ sudo sed -i 's/MIDTIERNANCY/\/opt\/cdp4\/midtier\/nancyfx/g' cdp4-web-services
cdp4@centos:~$ sudo sed -i 's/CDP4USER/cdp4_host/g' cdp4-web-services
cdp4@centos:~$ sudo chown 0.0 /etc/init.d/cdp4-web-services
cdp4@centos:~$ sudo chmod +x /etc/init.d/cdp4-web-services
cdp4@centos:~$ sudo mv cdp4-web-services /etc/init.d
cdp4@centos:~$ sudo chkconfig --add /etc/init.d/cdp4-web-services
```

The `cdp4server` supports the following commands:

```
service cdp4server start
service cdp4server stop
service cdp4server restart
service cdp4server status
```

Start the CDP4 Web Services with the following command:

```
cdp4@centos:~$ sudo service cdp4-web-services start
``` 

To verify that the CDP4 Web Services are running and can connect to the CDP4 Web Server, perorm a GET request using wget:

```
cdp4@centos:~$ wget --user=admin --password=pass http://localhost:5000/SiteDirectory
```

This will save the `SiteDirectory` object as a [[JSON|http://json.org]] file. You can inspect the contents of the file using `cat`.

```
cdp4@centos:~$ cat SiteDirectory
```

The output should look like the following:

```
[{"classKind":"SiteDirectory","createdOn":"2017-11-11T09:00:00.000Z","defaultParticipantRole":"34585c65-d20c-41de-b17c-40d611618eb8","defaultPersonRole":"e3b2f0f5-3e29-4ba3-94ba-05738e5b3307","domain":["8790fe92-d1fa-42ea-9520-e0ddac52f1ad","6a0f665a-d794-4d3e-9af9-24b336fbad35","26749965-69c5-4ef3-826d-ef45e63c4e15","2696d9eb-7715-4bb1-bf3f-5c44c1cbc5ab","36ca0c70-4e05-4736-8cfa-69b066e2433e","3169ffbe-19ad-4e3c-b655-cdb0159d32db","9f48ef62-7890-4283-aa63-80206d042330","5a938039-cfc2-460a-a306-621c70136b49","e045a98b-6cfe-44dd-86cf-4f9be382487f","7d75fa20-77e3-4b5f-a27c-19653cb08f33","c3bbc2d0-e650-4fc4-af3a-6d4ceddeed3a","18cfb947-980a-451e-8e6f-b740d2327905","d0c432e6-5a1a-45a3-a6d9-bf04d8079c0d","e674c1a2-8fcf-4b88-9c76-9edfdf6073c8","1d354256-7ec6-49cc-97fb-e6c70634c156","309be074-0a9e-46b9-98cd-1ad4ab05c7e4","e5b68ae3-544a-4d81-bf5f-45b3dfe202a1","1f254a92-f165-4020-9dfc-ea015ac492db","53bf20d0-b085-443d-9665-cb01686a2768","42557b89-bfe0-4c72-be94-f0f9002815f3","c52d8b32-6a9c-4ef4-87b6-1e4f97e28e96","9ae8f3d1-7d9d-4223-98c7-cf920ecaaaed","6c374b6b-971a-48ca-a8fe-3a69e4bed7b8","9f61bda9-a808-4baf-b20e-1a1725c31ec1","cf380be6-e400-44fd-abe1-b609229d9a7d","6ec9de88-0dcc-419e-bf02-4ed7c5f11d98","34f26b79-277a-492f-953f-bfd271e5a9b7","4f033a5d-a1c8-45ea-b3db-b43cbbc77447","8eb10ff7-4512-46d5-85a1-f2a91fd57abb","fb2fcc3b-091f-40dc-a5ac-fd7d9b1bf18b"],"domainGroup":[],"iid":"f8a8a10f-6eb2-4ab6-a544-26221066f869","lastModifiedOn":"2017-11-11T09:00:00.000Z","logEntry":[],"model":["c6766dd0-d0c2-4990-95a1-8ce958eba129"],"name":"RHEA CDP4 Site Directory","naturalLanguage":[],"organization":["44d1ff16-8195-47d0-abfa-163bbba9bf39","1f57e78a-1ecf-4fdc-ad92-0da32ad3f2e8","f0cd3d14-cd6c-4e0a-98cb-93024cd8a794","c4e6b931-a564-4cb6-a35b-44f114d3dd50","57f04906-8bb8-440e-afb3-0cfc64d65421","4e6b5f26-148a-4c30-9e7c-4320f8af7dac"],"participantRole":["34585c65-d20c-41de-b17c-40d611618eb8","603846ff-8180-404b-a254-1facb7ea80e6","2670c6a0-9d73-432e-a91e-ea8ca5e909a2","4ae99817-87c8-4b1e-8fff-a04cad2abfdd","48a088ba-8aa2-4801-9e5c-183253b146e8","9a7fb66d-4f20-4ec6-b5be-44ec0248a8fb","31691b85-7869-4040-a447-38bf11c2f4ca"],"person":["1c2466ed-ddb9-4546-b458-5b3dbcb58924"],"personRole":["e3b2f0f5-3e29-4ba3-94ba-05738e5b3307","9282040e-a137-4232-ac36-b6643cc2956e","7a528a44-d1e3-4c5a-b43e-2ed7c13875b4"],"revisionNumber":1,"shortName":"RHEA-CDP-SiteDir","siteReferenceDataLibrary":["bff9f871-3b7f-4e57-ac82-5ab499f9baf5"]}]
```

> Note: the default username and password for the CDP4 Web Services is `admin` and `pass`. Use the [[CDP4 IME|http://products.rheagroup.com/cdp4]] to connect to the CDP4 Web Services you just installed, change the password and more users.

## Configure nginx

SELinux may be configured to prevent any connection, this needs to be enabled. Run the following command:

```
cdp4@centos:~$ sudo setsebool -P httpd_can_network_connect true
```

Update the nginx configuration with the following server section:
  - replace the `SERVERNAME` token with the ip-addres or hostname of the server
  - replade the `ROOTPATH` token with the path to the CDP4 Web Services installation: /opt/cdp4/midtier/nancyfx
  - replace the `PROXYPASS` token with the ip and port the CDP4 Web Services are listening: http://127.0.0.1:5000

```
server {
        listen 80;
        server_name SERVERNAME;
        root ROOTPATH;

        location / {
                proxy_pass PROXYPASS;
        }
    }

```

Verify that the nginx configuration has no errors

```
cdp4@centos:~$ sudo nginx -t
```

In case there are no errors in the nginx configuration, reload nginx.

```
cdp4@centos:~$ sudo service nginx reload
```

The CDP4 Web Services should not be available via the web browser of a device connected to the same network as the CDP4 Web Services are. Navigate to the following url `http://SERVERNAME/SiteDirectory`. You should be prompted for a username and password. The same username and password apply: `admin` and `pass`. The same JSON content should be displayed in the browser as was downloaded in the earlier using `wget` on the linux box hosting the CDP4 Web Services.

Provided the CDP4 Web Services have been installed on a linux box that is exposed to the public internet, it is now possible to install an [[Lets's Encrypt|https://letsencrypt.org]] SSL certificate.

> It is recommended to always make use of nginx with SSL to expose the CDP4 Web Services. The CDP4 Web Services makes use of Basic Authentication, the username and password are transmitten only encoded as a base64 string.

## Clean Up

The last step is to clean up the files that were downloaded and are no longer needed.

```
cdp4@centos:~$ rm cdp4server.sql
cdp4@centos:~$ rm CDP4WebServices-4.0.0.zip
```
## SSL and Certbot

Install `Certbot`, an easy-to-use automatic client that fetches and deploys SSL/TLS certificates for your webserver, to acquire SSL/TLS certificates from [[Lets's Encrypt|https://letsencrypt.org]].