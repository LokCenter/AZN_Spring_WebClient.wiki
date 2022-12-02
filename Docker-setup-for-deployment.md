**Please replace every placeholder for PASSWORD with an unique and save password.**
# Prerequisites
* Docker installed
* Github CLI Installed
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
Login to github
```sh
gh auth
```

Clone both Projects
```sh
gh repo clone LokCenter/AZN_Spring_WebClient
gh repo clone LokCenter/AZN_Spring_ResourceServer
```