# Contents
1. [Documentation](#Documentation)
    1. [Why Docker?](#why-docker)
    1. [Dockerfile](#dockerfile)
    1. [GitHub](#github)
    1. [Own network and start arguments](#own-network-and-start-arguments)
1. [Setup manual](#setup-manual)
    1. [Disclaimer](#disclaimer)
    1. [Prerequisites](#prerequisites)
    1. [Networking](#Networking)
    1. [PostgreSQL](#PostgreSQL)
        1. [Setup without backup](#Setup-without-backup)
            1. [Setup database](#Setup-database)
            1. [Enable backups](#enable-backups)
        1. [Setup from backup](#Setup-from-backup)
        1. [Backup automation](#Backup-automation)
    1. [Memcached](#Memcached)
    1. [Project packages](#Project-packages)
        1. [Resource Server](#Resource-Server)
        1. [Web Client](#Web-Client)
            1. [Without SSL](#Without-SSL)
            1. [With SSL](#with-ssl)
1. [Docker run arguments](#docker-run-arguments)

# Documentation
## Why Docker
Docker can save a lot of time by reducing the number of problems caused by, for example, dependencies that have problems with each other. In addition, the project can be installed fairly quickly and without issues on any system running Docker, provided that the hardware requirements are met. In addition, the connections between services no longer require IP addresses, but only the names of the containers. Updates are also easier to perform, since only the containers need to be replaced, instead of having to install and update new dependencies with each update.

## Dockerfile
The original Dockerfile was taken from Spring's official documentation and adapted to the project's purposes.
The creation of the image has two steps.
In the first step, a container is created where all the required dependencies are installed and then the web client or resource server. During the installation, the tests are disabled, which will be discussed later.
In the second step, the required data is copied to a new image and reordered. Now the entry point was set, so that the program can be executed later. At the very end, the container is given a name.

## GitHub
GitHub offers the option to automate some things with GitHub Actions.
In this project, it has been specified that as soon as changes are pushed, specified tests are run and if these tests are successful, a Docker image is automatically created. Therefore, during installation, all tests are skipped because they have already been run successfully. This has the advantage that the images are only created if all tests are successful, verifying that it is very likely to run without problems.

## Own network and start arguments
A separate network was created within Docker. This has the advantage that, for example, the resource server no longer needs the IP address of the data bank, but only the name of the container (here, for example, PostgreSQL).
Some data should not be written permanently into the code, because otherwise we can't create the images via GitHub, because otherwise the passwords and tokens could be read out of the code. To get around this, some start arguments are needed when the container is started. These are then stored in the Container as Environment Variables and can then be read by the application. If there is already data in the code, it will only be used if no start arguments are set.

# Setup manual
## Disclaimer
**Make sure you use safe passwords, when creating the following containers.**

## Prerequisites
* Docker installed
* Active internet connection
* GitHub account with permission to read/clone the repository

## Networking
Create a new user-defined bridge network in order to be able to use aliases instead of IPs. [Further information](https://docs.docker.com/network/bridge/)
```sh
docker network create azn
```
## PostgreSQL

Get docker image
```sh
docker pull postgres
```
### Setup without backup
Start container
```sh
docker run \
--detach \
--restart unless-stopped \
--network azn \
-e POSTGRES_USER=postgres \
-e POSTGRES_PASSWORD=PASSWORD \
--name postgres \
-v /postgres/data:/var/lib/postgresql/data \
-v /postgres/backup_wal:/backup_wal \
-v /postgres/basebackup:/basebackup \
-d postgres
```
#### Setup database

1. Enter psql
    ```sh
    docker exec -it postgres psql -U postgres
    ```
1. Create user azn
    ```psql
    create user azn with password 'PASSWORD' ;
    ```
1. Create database azn
    ```psql
    create database azn ;
    ```
1. Grant all permission of database azn to user azn
    ```psql
    GRANT ALL ON DATABASE azn TO azn ;
    ```
1. Set ownership of database azn to user azn
    ```psql
    alter database azn OWNER TO azn ;
    ```
1. Connect to azn
    ```psql
    \c azn
    ```
1. Enable PostgreSQL hstore extension
    ```psql
    CREATE EXTENSION hstore;
    ```

#### Enable backups

1. Enter the bash of the Container and change the owner of '/backup_wal' and '/basebackup' to postgres
    ```sh
    docker exec -it postgres bash
    chown -R postgres:postgres /basebackup
    chown -R postgres:postgres /backup_wal
    ```
1. Exit and stop the container
1. Change the following properties in postgresql.conf
    ```sh
    wal_level = replica
    #max_wal_size = 1GB
    #min_wal_size = 80MB
    archive_mode = on
    archive_command = 'test ! -f /backup_wal/%f && cp %p /backup_wal/%f'
    archive_timeout = 3600
    ```
1. Start the container
1. Base updates can be made with the pg_basebackup command or [automate it](#Backup-automation).

### Setup from backup

1. Start Container
    ```sh
    docker run \
    --detach \
    --restart unless-stopped \
    --network azn \
    -e POSTGRES_USER=postgres \
    -e POSTGRES_PASSWORD=PASSWORD \
    --name postgres \
    -v /postgres/data:/var/lib/postgresql/data \
    -v /postgres/backup_wal:/backup_wal \
    -v /postgres/basebackup:/basebackup \
    -d postgres
    ```
1. Put all your WAL files since the creation of the backup into '/postgres/backup_wal/' with the **original timestamp**
1. Enter the bash of the Container and change the owner of '/backup_wal' and '/basebackup' and all its contents to postgres
    ```sh
    docker exec -it postgres bash
    chown -R postgres:postgres /basebackup
    chown -R postgres:postgres /backup_wal
    ```
1. Exit and stop the container
1. Wipe all files from '/postgres/data'
1. Unpack and copy the backup into the directory
    ```sh
    tar -xvf /PATH-TO-BACKUP/base.tar.gz -C /postgres/data/
    tar -xvf /PATH-TO-BACKUP/pg_wal.tar.gz -C /postgres/data/pg_wal/
    cp /PATH-TO-BACKUP/backup_manifest /postgres/data/
    ```
1. Change in postgresql.conf
    ```sh
    restore_command = 'cp /backup_wal/%f %p'
    ```
1. Add a empty file named 'recovery.signal' to '/postgres/data/'
1. Start the container

### Backup automation

Write the following script into a bash file and schedule it with crontab to be executed every 30 days.
```sh
DATE="$(date +"%Y-%m-%d_%H:%M")"
screen -AmdS Backup docker exec -it postgres pg_basebackup -U postgres -D /basebackup/$DATE -Ft -z -Xs -P
find /postgres/basebackup/* -type d -mmin +86400 -exec rm -rf {} \;
find /postgres/backup_wal/* -type f -mmin +86400 -exec rm -rf {} \;
```

## Memcached

1. Get docker image
    ```sh
    docker pull memcached
    ```
1. Start container
    ```sh
    docker run \
    --detach \
    --restart unless-stopped \
    --network azn \
    --name memcached \
    -d memcached
    ```

## Project packages
Login to github via docker
```sh
docker login ghcr.io -u USERNAME -p PASSWORD
```
### Resource Server

1. Get docker image
    ```sh
    docker pull ghcr.io/lokcenter/azn_spring_resourceserver:main
    ```
1. Set your values for the specified variables and then start the resource server
    ```sh
    docker run \
    -d \
    --restart unless-stopped \
    --network azn \
    --name aznrserver \
    -e spring_datasource_username=azn \
    -e spring_datasource_password=PASSWORD \
    -e spring_cloud_azure_active-directory_credential_client-id=CLIENT-ID \
    -e spring_cloud_azure_active-directory_credential_client-secret=CLIENT-SECRET \
    -e spring_cloud_azure_active-directory_profile_tenant-id=TENANT-ID \
    -e spring_mail_host=smtp.office365.com \
    -e spring_mail_port=587 \
    -e spring_mail_username=EMAIL \
    -e spring_mail_password=PASSWORD \
    -e spring_mail_properties_mail_smtp_auth=true \
    -e spring_mail_properties_mail_smtp_starttls_enable=true \
    -t ghcr.io/lokcenter/azn_spring_resourceserver:main
    ```

### Web Client
Get docker image
```sh
docker pull ghcr.io/lokcenter/azn_spring_webclient:main
```

#### Without SSL
Set your values for the specified variables and then start the web client
```sh
docker run \
-d \
-p 8880:8880 \
--restart unless-stopped \
--name aznwserver \
--network azn \
-e server_port=8880 \
-e azure_activedirectory_client-id=CLIENT-ID \
-e azure_activedirectory_client-secret=CLIENT-SECRET \
-e azure_activedirectory_tenant-id=TENANT-ID \
-t ghcr.io/lokcenter/azn_spring_webclient:main
```

#### With SSL

Set your values for the specified variables and then start the web client
```sh
docker run \
-d \
-p 443:443 \
-p 80:80 \
--restart unless-stopped \
--name aznwserver \
--network azn \
-e server_port=443 \
-e server_port_http=80 \
-e spring_profiles_active=prod \
-e azure_activedirectory_client-id=CLIENT-ID \
-e azure_activedirectory_client-secret=CLIENT-SECRET \
-e azure_activedirectory_tenant-id=TENANT-ID \
-e server_ssl_key-store=/app/persistent/SSL_CERTIFICATE.p12 \
-e server_ssl_key-store-password=PASSWORD \
-e server_ssl_keyStoreType=PKCS12 \
-e server_ssk_keyAlias=ALIAS \
-e server_ssl_enabled=true \
-v /PATH_TO_SSL:/app/persistent \
-t ghcr.io/lokcenter/azn_spring_webclient:main
```


## Docker run arguments
For most run arguments used in this project a definition can be found in [dockers official documentation](https://docs.docker.com/engine/reference/run/).

Definition for the majority '-e' uses:
* POSTGRES_USER = set a username for your database (if you recreate the database with existing data make sure to use the same username as on initial creation.)
* POSTGRES_PASSWORD = set a password for your user
* spring_datasource_username = define the username for your database here
* spring_datasource_password = define the password for your database here
* spring_cloud_azure_active-directory_credential_client-id = Client ID to use when performing service principal authentication with Azure
* spring_cloud_azure_active-directory_credential_client-secret = Client secret to use when performing service principal authentication with Azure
* spring_cloud_azure_active-directory_app-id-url = MS App the Ressource Server should use
* spring_cloud_azure_active-directory_profile_tenant-id = Azure Tenant ID
* server_port = Port the server should listen on
* azure_activedirectory_client-id = Registered application ID in Azure AD
* azure_activedirectory_client-secret = API Access Key of the registered application.
* azure_activedirectory_tenant-id = Azure Tenant ID.
* server_ssl_key-store = Path to SSL Certificate inside the project (should not be changed)
* server_ssl_key-store-password = password that was used for the SSL_certificate
* server_ssl_keyStoreType = Store type of the SSL-Certificate (Recommended is PKCS12)
* server_ssk_keyAlias = Alias set for the SSL-Certificate
* server_ssl_enabled = Enforce the use of SSL
* spring_mail_host = stores the host address for the Spring Framework's email server configuration
* spring_mail_port = variable stores the port number for the Spring Framework's email server configuration
* spring_mail_username = variable for the email 
* spring_mail_password = variable for the password
* spring_mail_properties_mail_smtp_auth = true
* spring_mail_properties_mail_smtp_starttls_enable = true

For further information regarding azure authentication. [Click here](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#microsoft-identity-platform)
