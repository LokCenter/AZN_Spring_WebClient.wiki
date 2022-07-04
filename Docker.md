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
docker run --detach -p 3306:3306 --restart unless-stopped --name mariadb --env MARIADB_USER=azn --env MARIADB_PASSWORD=615465489156 --env MARIADB_ROOT_PASSWORD=615465489156  mariadb:latest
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

# Redis
```sh
docker pull redis
docker run --detach -p 6379:6379 --restart unless-stopped --name redis -d redis redis-server --save 60 1 --loglevel warning
docker exec -it redis redis-cli
```
```redis
config set requiredpass 615465489156
```

# Cassandra
```sh
docker pull cassandra
docker run --detach -p 9142:9142 --restart unless-stopped --name cassandra -d cassandra
```
install text editor for container (in this case nano)
```sh
docker exec -it cassandra bash -c 'apt-get -y update && apt -y install nano'
docker exec -it cassandra bash
nano /etc/cassandra/cassandra.yaml
```
Edit the cassandra.yaml (/etc/cassandra/cassandra.yaml) and change the following properties
* authorizer : CassandraAuthorizer
* authenticator : PasswordAuthenticator
```sh
docker restart cassandra
```
```sh
docker exec -it cassandra cqlsh
```