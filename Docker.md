# Prerequisites
* Docker installed
* Active internet connection

# Networking
Create a new user-defined bridge network in order to be able to use aliases instead of ips. [Further information](https://docs.docker.com/network/bridge/)
```sh
docker network create azn
```

# Redis
Install and run Redis
```sh
docker pull redis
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
get docker image of mariadb
```sh
docker pull mariadb
```
start an instance with automatic restart in cased it wasnt stopped on purpose and set password for root and also create a new user with a password
```sh
docker run -v /mariadb/:/var/lib/mysql --detach --network azn --restart unless-stopped --name mariadb --env MARIADB_USER=azn --env MARIADB_PASSWORD=PASSWORD --env MARIADB_ROOT_PASSWORD=PASSWORD mariadb:latest
```
connect to sql shell
```sh
docker exec -it mariadb mysql -u root -p
```
Create database azn

```sql
create database azn;
```
give user azn all privileges on database azn without grant permission

```sql
grant all privileges on azn.* to 'azn'@'%';
flush privileges;
```

# To be written
```sh
docker run -d -p 8880:8880 --restart unless-stopped --name aznwserver --network azn -t azn_wserver
docker run -d --restart unless-stopped --network azn --name aznrserver -t azn_rserver
```