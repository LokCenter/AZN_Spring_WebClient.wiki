# Prerequisites
* Docker installed
# Mariadb
get docker image of mariadb

```sh
docker pull mariadb
```

Start an instance with open port to outside and automatic restart in cased it wasnt stopped on purpose and set password for root and also create a new user

On deployment the "-p" statement will be removed, so the database cannot be accessed from the outside anymore.

```sh
docker run --detach -p 3306:3306 --restart unless-stopped --name mariadb --env MARIADB_USER=azn --env MARIADB_PASSWORD=615465489156 --env MARIADB_ROOT_PASSWORD=615465489156  mariadb:latest`
```
connect to sql shell

```sh
docker exec -it mariadb mysql -u root -p
```

create database azn and give user "azn" all privileges on it without grant permission

```sql
create database azn;
grant all privileges on azn.* to 'azn'@'%';
flush privilges;
```