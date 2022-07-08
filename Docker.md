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

# Cassandra
Install and run cassandra
```sh
docker pull cassandra
mkdir /cassandra
docker run --detach -p 9042:9042 --restart unless-stopped --name cassandra -v /cassandra:/var/lib/cassandra -d cassandra
```
install text editor for container (in this case nano) and enter container bash
```sh
docker exec -it cassandra bash -c 'apt-get -y update && apt -y install nano'
docker exec -it cassandra bash
```
Enter the configuration file cassandra.yaml (/etc/cassandra/cassandra.yaml) and change the following properties then save and exit the container
```sh
nano /etc/cassandra/cassandra.yaml
```
* authorizer : CassandraAuthorizer
* authenticator : PasswordAuthenticator

Restart cassandra container
```sh
docker restart cassandra
```
Enter CQL Shell
```sh
docker exec -it cassandra cqlsh -u cassandra -p cassandra
```
Change the default password for the user casssandra
```cql
ALTER USER cassandra WITH PASSWORD 'PASSWORD';
```
Create new user azn
```cql
CREATE USER azn WITH PASSWORD 'PASSWORD';
```
Create keyspace and give user azn all permissions on it
```cql
create keyspace azn with replication = {'class': 'SimpleStrategy', 'replication_factor': 1};
grant all permissions on keyspace azn to azn;
```


First container
```sh
docker run -v /cassandra:/var/lib/cassandra -d -p 7000:7000 -p 9042:9042 --restart unless-stopped -e CASSANDRA_BROADCAST_ADDRESS=192.168.55.49 --name cassandra -d cassandra
```
if the first container must be recreated:

Please prefix the file with [file:///] for local files and [file://<server>/] for remote files.
```sh
docker run -v /cassandra:/var/lib/cassandra -d -p 7000:7000 -p 9042:9042 --restart unless-stopped -e CASSANDRA_BROADCAST_ADDRESS=192.168.55.49 --name cassandra -d cassandra -Dcassandra.config=/path/to/cassandra.yaml
```
```sh
docker exec -it cassandra bash
cqlsh
```
```cql
UPDATE system.local SET cluster_name = 'AZN_Cluster' where key='local';
```
Second container on another pc
```sh
docker run --detach -p 7000:7000 --restart unless-stopped -e CASSANDRA_CLUSTER_NAME=AZN_Cluster -e CASSANDRA_BROADCAST_ADDRESS=192.168.55.50 -e CASSANDRA_SEEDS=192.168.55.49 --name cassandra -d cassandra
```