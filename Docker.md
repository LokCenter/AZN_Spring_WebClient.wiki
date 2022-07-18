# Prerequisites
* Docker installed
* active internet connection

# Redis
Install and run Redis
```sh
docker pull redis
docker run --detach -p 6379:6379 --restart unless-stopped --name redis -d redis redis-server --save 60 1 --loglevel warning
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
start an instance with open port to outside and automatic restart in cased it wasnt stopped on purpose and set password for root and also create a new user
On deployment the "-p" statement will be removed, so the database cannot be accessed from the outside anymore.
```sh
docker run -v /mariadb --detach -p 3306:3306 --restart unless-stopped --name mariadb --env MARIADB_USER=azn --env MARIADB_PASSWORD=PASSWORD --env MARIADB_ROOT_PASSWORD=PASSWORD mariadb:latest
```
connect to sql shell
```sh
docker exec -it mariadb mysql -u root -p
```
create database azn

```sql
create database azn;
```
give user azn all privileges on database azn without grant permission

```sql
grant all privileges on azn.* to 'azn'@'%';
flush privileges;
```