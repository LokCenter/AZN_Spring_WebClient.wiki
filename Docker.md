# CONTENTS

  <ol>
   <li>
      <a href="#Documentation">Documentation</a>
      <ul>
        <li><a href="#why-docker">Why Docker</a></li>
        <li><a href="#dockerfile">Dockerfile</a></li>
        <li><a href="#github">GitHub</a></li>
        <li><a href="#own-network-and-start-arguments">Own network and start arguments</a></li>
      </ul>
   </li>
   <li>
      <a href="#setup-manual">Setup manual</a>
      <ul>
        <li><a href="#disclaimer">Disclaimer</a></li>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#networking">Networking</a></li>
        <li><a href="#postgresql">PostgreSQL</a></li>
        <li><a href="#memcached">Memcached</a></li>
        <li><a href="#project-packages">Project packages</a></li>
        <ul>
          <li><a href="#resource-server">Resource Server</a></li>
          <li><a href="#web-client">Web Client</a></li>
        </ul>
        <li><a href="#docker-run-arguments">Docker run arguments</a></li>
      </ul>
   </li>
  </ol>

# Documentation
## Why Docker
Docker can save a lot of time by reducing the number of problems caused by, for example, dependencies that have problems with each other. In addition, the project can be installed fairly quickly and without issues on any system running Docker, provided that the hardware requirements are met. In addition, the connections between services no longer require IP addresses, but only the names of the containers. Updates are also easier to perform, since only the containers need to be replaced, instead of having to install and update new dependencies with each update.

## Dockerfile
The original Dockerfile was taken from Spring's official documentation and adapted to the project's purposes.
The creation of the image has two steps.
In the first step, a container is created where all the required dependencies are installed and then the web client or resource server. During the installation, the tests are disabled, which will be discussed later.
In the second step, the required data is copied to a new image and reordered. Now the entry point was set, so that the program can be executed later. At the very end, the container is given a name.

## GitHub
GitHub offers the option to automate some things with GitHub Actions.
In this project, it has been specified that as soon as changes are pushed, specified tests are run and if these tests are successful, a Docker image is automatically created. Therefore, during installation, all tests are skipped because they have already been run successfully. This has the advantage that the images are only created if all tests are successful, verifying that it is very likely to run without problems.

## Own network and start arguments
A separate network was created within Docker. This has the advantage that, for example, the resource server no longer needs the IP address of the data bank, but only the name of the container (here, for example, PostgreSQL).
Some data should not be written permanently into the code, because otherwise we can't create the images via GitHub, because otherwise the passwords and tokens could be read out of the code. To get around this, some start arguments are needed when the container is started. These are then stored in the Container as Environment Variables and can then be read by the application. If there is already data in the code, it will only be used if no start arguments are set.

# Setup manual
## Disclaimer
**Make sure you use safe passwords, when creating the following containers.**

## Prerequisites
* Docker installed
* Active internet connection
* GitHub account with permission to read/clone the repository

## Networking
Create a new user-defined bridge network in order to be able to use aliases instead of IPs. [Further information](https://docs.docker.com/network/bridge/)
```sh
docker network create azn
```
## ProstgreSQL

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

#### On initial setup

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
## Memcached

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

## Project packages
Login to github via docker
```sh
docker login ghcr.io -u USERNAME -p PASSWORD
```
### Resource Server
Get docker image
```sh
docker pull ghcr.io/lokcenter/azn_spring_resourceserver:main
```
Set your values for the specified variables and then start the resource server
```sh
docker run \
-d \
--restart unless-stopped \
--network azn \
--name aznrserver \
-e spring_datasource_username=USERNAME \
-e spring_datasource_password=PASSWORD \
-e spring_cloud_azure_active-directory_credential_client-id=CLIENT-ID \
-e spring_cloud_azure_active-directory_credential_client-secret=CLIENT-SECRET \
-e spring_cloud_azure_active-directory_profile_tenant-id=TENANT-ID \
-v /persistent:/app/persistent \
-t ghcr.io/lokcenter/azn_spring_resourceserver:main
```

### Web Client
Get docker image
```sh
docker pull ghcr.io/lokcenter/azn_spring_webclient:main
```
Set your values for the specified variables and then start the web client
```sh
docker run \
-d \
-p 8880:8880 \
--restart unless-stopped \
--name aznwserver \
--network azn \
-e azure_activedirectory_client-id=CLIENT-ID \
-e azure_activedirectory_client-secret=CLIENT-SECRET \
-e azure_activedirectory_tenant-id=TENANT-ID \
-v /persistent:/app/persistent \
-t ghcr.io/lokcenter/azn_spring_webclient:main
```

## Docker run arguments
For most run arguments used in this project a definition can be found in [dockers official documentation](https://docs.docker.com/engine/reference/run/).

Definition for all '-e' uses:
* POSTGRES_USER = set a username for your database (if you recreate the database with existing data make sure to use the same username as on initial creation.)
* POSTGRES_PASSWORD = set a password for your user
* spring_datasource_username = define the username for your database here
* spring_datasource_password = define the password for your database here
* spring_cloud_azure_active-directory_credential_client-id = Client ID to use when performing service principal authentication with Azure
* spring_cloud_azure_active-directory_credential_client-secret = Client secret to use when performing service principal authentication with Azure
* spring_cloud_azure_active-directory_profile_tenant-id = Azure Tenant ID
* azure_activedirectory_client-id = Registered application ID in Azure AD
* azure_activedirectory_client-secret = API Access Key of the registered application.
* azure_activedirectory_tenant-id = Azure Tenant ID.

For further information regarding azure authentication. [Click here](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#microsoft-identity-platform)
