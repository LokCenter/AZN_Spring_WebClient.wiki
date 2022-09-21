# Prerequisites
* Docker installed
* Active internet connection
* Github account with permission to read/clone the repository

# Networking
Create a new user-defined bridge network in order to be able to use aliases instead of ips. [Further information](https://docs.docker.com/network/bridge/)
```sh
docker network create azn
```

# Cassandra
Install cassandra
```sh
docker pull cassandra
```
Run cassandra
```sh
docker run --detach --restart unless-stopped -p 7000:7000 --network azn -e CASSANDRA_CLUSTER_NAME=AZN_Cluster -e CASSANDRA_BROADCAST_ADDRESS=IPADRESS -e CASSANDRA_SEEDS=IPADDRESS -e CASSANDRA_LISTEN_ADDRESS=IPADDRESS--name cassandra -v /cassandra:/var/lib/cassandra -d cassandra
```
Install text editor for container (in this case nano) and enter container bash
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
```cqlsh
ALTER USER cassandra WITH PASSWORD 'PASSWORD';
```
Create new user azn
```cqlsh
CREATE USER azn WITH PASSWORD 'PASSWORD';
```
Create keyspace and give user azn all permissions on it
```cqlsh
create keyspace azn with replication = {'class': 'SimpleStrategy', 'replication_factor': 1};
grant all permissions on keyspace azn to azn;
```

# Memcached
Will be written later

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
docker pull ghcr.io/lokcenter/azn_spring_webclient:main
```
Start the web client
```sh
docker run -d -p 8880:8880 --restart unless-stopped --name aznwserver --network azn -t ghcr.io/lokcenter/azn_spring_webclient:main
```