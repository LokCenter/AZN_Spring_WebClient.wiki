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
-e POSTGRES_PASSWORD=mysecretpassword \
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
Start the resource server
```sh
docker run \
-d \
--restart unless-stopped \
--network azn \
--name aznrserver \
-t ghcr.io/lokcenter/azn_spring_resourceserver:main
```

## Web Client
Get docker image
```sh
docker pull ghcr.io/lokcenter/azn_spring_webclient:main
```
Start the web client
```sh
docker run \
-d \
-p 8880:8880 \
--restart unless-stopped \
--name aznwserver \
--network azn \
-t ghcr.io/lokcenter/azn_spring_webclient:main
```