# Prerequisites
* Docker installed
* Active internet connection
* Github account with permission to read/clone the repository

# Networking
Create a new user-defined bridge network in order to be able to use aliases instead of ips. [Further information](https://docs.docker.com/network/bridge/)
```sh
docker network create azn
```

# Redis
Get docker image of Redis
```sh
docker pull redis
```
Start an instance with automatic restart if not stopped manually
```sh
docker run --detach --network azn --restart unless-stopped --name redis -d redis redis-server --save 60 1 --loglevel warning
```
Enter redis-cli
```sh
docker exec -it redis redis-cli
```
Set password
```redis
config set requiredpass PASSWORD
```

# MariaDB
Get docker image of MariaDB
```sh
docker pull mariadb
```
Start an instance with automatic restart if not stopped manually and set a password for root and also create a new user with a password.
A persistent storage location is also defined. In this case /mariadb
```sh
docker run -v /mariadb/:/var/lib/mysql --detach --network azn --restart unless-stopped --name mariadb --env MARIADB_USER=azn --env MARIADB_PASSWORD=PASSWORD --env MARIADB_ROOT_PASSWORD=PASSWORD mariadb:latest
```
Connect to sql shell
```sh
docker exec -it mariadb mysql -u root -p
```
Create database azn

```sql
create database azn;
```
Grant user 'azn' all privileges on database 'azn' without grant permission

```sql
grant all privileges on azn.* to 'azn'@'%';
flush privileges;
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
docker run -d --restart unless-stopped --network azn --name aznrserver -t ghcr.io/lokcenter/azn_spring_resourceserver:main
```

## Web Client
Get docker image
```sh
docker pull docker pull ghcr.io/lokcenter/azn_spring_webclient:main
```
Start the web client
```sh
docker run -d -p 8880:8880 --restart unless-stopped --name aznwserver --network azn -t docker pull ghcr.io/lokcenter/azn_spring_webclient:main
```