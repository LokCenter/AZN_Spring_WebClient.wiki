# Prerequisites
* Docker installed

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

Restart cassandra container
```sh
docker restart cassandra
```
Enter CQL Shell
```sh
docker exec -it cassandra cqlsh
```