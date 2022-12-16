# Disclaimer
**Make sure you use safe passwords, when creating the following containers.**

# Prerequisites
* Docker installed
* Active internet connection
* Github account with permission to read/clone the repository

# Networking
Create a new user-defined bridge network in order to be able to use aliases instead of ips. [Further information](https://docs.docker.com/network/bridge/)
```sh
docker network create azn
```
# ProstgreSQL

Get docker image
```sh
docker pull postgres
```
Start container
```sh
docker run \
--detach \
--restart unless-stopped \
--network azn \
-e POSTGRES_USER=postgres \
-e POSTGRES_PASSWORD=PASSWORD \
--name postgres \
-v /postgres:/var/lib/postgresql/data \
-d postgres
```

### On initial setup

Enter psql
```sh
docker exec -it postgres psql -U postgres
```
Create user azn
```psql
create user azn with password 'PASSWORD' ;
```
Create database azn
```psql
create database azn ;
```
Grant all permission of database azn to user azn
```psql
GRANT ALL ON DATABASE azn TO azn ;
```
Set ownership of database azn to user azn
```psql
alter database azn OWNER TO azn ;
```
Enable PostgreSQL hstore extension
```psql
CREATE EXTENSION hstore;
```
# Memcached

Get docker image
```sh
docker pull memcached
```
Start container
```sh
docker run \
--detach \
--restart unless-stopped \
--network azn \
--name memcached \
-d memcached
```

# Project packages
Login to github via docker
```sh
docker login ghcr.io -u USERNAME -p PASSWORD
```
## Resource Server
Get docker image
```sh
docker pull ghcr.io/lokcenter/azn_spring_resourceserver:main
```
Set your values for the specified variables and then start the resource server
```sh
docker run \
-d \
--restart unless-stopped \
--network azn \
--name aznrserver \
-e spring_datasource_username=USERNAME \
-e spring_datasource_password=PASSWORD \
-e spring_cloud_azure_active-directory_credential_client-id=CLIENT-ID \
-e spring_cloud_azure_active-directory_credential_client-secret=CLIENT-SECRET \
-e spring_cloud_azure_active-directory_profile_tenant-id=TENANT-ID \
-e debug=BOOLEAN \
-v /persistent:/app/persistent \
-t ghcr.io/lokcenter/azn_spring_resourceserver:main
```

## Web Client
Get docker image
```sh
docker pull ghcr.io/lokcenter/azn_spring_webclient:main
```
Set your values for the specified variables and then start the web client
```sh
docker run \
-d \
-p 8880:8880 \
--restart unless-stopped \
--name aznwserver \
--network azn \
-e azure_activedirectory_client-id=CLIENT-ID \
-e azure_activedirectory_client-secret=CLIENT-SECRET \
-e azure_activedirectory_tenant-id=TENANT-ID \
-e debug=BOOLEAN \
-e logging_level_org_springframework_web=LOG-LEVEL_SPRING \
-e spring_mvc_log-request-details=BOOLEAN \
-v /persistent:/app/persistent \
-t ghcr.io/lokcenter/azn_spring_webclient:main
```