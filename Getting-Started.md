The following page guides you step by step to setup and run ListOf in a **local development environment**. For a deployment to **production**, follow the same steps and refer to the page [Production Deployment](/Production-Deployment).

# Requirements

## Install Docker
ListOf has been fully containerized with Docker to ensure easy deployment and portability. To add the Docker repository to your Linux machine, execute the following commands in a terminal window.
```shell
$ sudo apt-get update
$ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

Install Docker Community Edition.
```shell
$ sudo apt-get update
$ sudo apt-get install docker-ce
```

Add your user to the docker group to setup its permissions. **Make sure to restart your machine after executing this command.**
```shell
$ sudo usermod -a -G docker <username>
```

## Install Docker Compose
Execute the following command in a terminal window.
```shell
$ sudo apt install docker-compose
```


---


# Setup Your Instance

## Create Configuration File
Create a text file named `.env` at the root of the repository using the template below. This file is used by Docker Compose to load configuration parameters into environment variables. Make sure to update the `postgres` user password for both `POSTGRES_PASSWORD` and `DATABASE_URL` parameters. Also make sure to update the values for the OAuth providers.

```ini
# DB
# Parameters used by listof-db container to create the PostgreSQL database
POSTGRES_DB=listof
POSTGRES_USER=postgres
POSTGRES_PASSWORD=change_me

# GRAPHQL
# Parameters used by listof-graphql container to connect to the database
DATABASE_URL=postgres://postgres:change_me@db:5432/listof

# API
# Parameters used by listof-api container for OAuth authentication
# Github parameters
GITHUB_CLIENT_ID=change_me
GITHUB_CLIENT_SECRET=change_me

# Google parameters
GOOGLE_CLIENT_ID=change_me
GOOGLE_CLIENT_SECRET=change_me

# APP
# Parameters used by listof-app container
HOST_NAME=https://localhost
NODE_ENV=development
```

## SSL Certificate
The Flask API and the web app are served by an Nginx web server with SSL encryption (https). In order to encrypt http requests when running the project locally, you must generate a self-signed certificate and its corresponding private key. Execute the following command from the root of the repository.
```shell
$ cd listof
$ openssl req -x509 -newkey rsa:4096 -nodes -out ./nginx/config/cert.pem -keyout ./nginx/config/key.pem -days 365
```
You will be prompted a couple of questions which you can answer following this example:
```
Country Name (2 letter code) [AU]:CN
State or Province Name (full name) [Some-State]:Shanghai
Locality Name (eg, city) []:Shanghai
Organization Name (eg, company) [Internet Widgits Pty Ltd]:ListOf
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:localhost
Email Address []:
```

## Create Public & Private Keys
Public and private keys are needed to sign the JSON Web Token used by the web application when sending http requests to the Flask API. To generate the keys, execute the following command from the root of the repository.
```shell
$ cd listof
$ openssl genrsa -out private.pem 2048 && openssl rsa -in private.pem -pubout > public.pem
```

## Create Docker Network
This custom network is used to connect the different containers between each others.
```shell
$ docker network create listof-network
```

## Create Docker Volume
Due to Docker compatibility issues on Windows machines, we recommend to manually create a Docker volume instead of directly mounting external folders in `docker-compose.yml`. This volume will be used to persist the data stored in the PostgreSQL database. Execute the following command.
```shell
$ docker volume create listof-db-volume
```

## Build Docker Images
Go to the project root and execute the following command in your terminal window.
```shell
$ cd listof
$ docker-compose build --no-cache
```


---


# Run Your Instance

## Run Docker Containers
To start all the Docker containers as deamons, go to the project root and execute the following command in your terminal window.
```shell
$ cd listof
$ docker-compose up -d db graphql api app nginx
```

Individual components can be accessed at the following addresses:
* Web application: `https://localhost`
* Flask API Swagger Documentation: `https://localhost/listof/api/doc`

Note access to GraphiQL and the PostgreSQL database is restricted by default to avoid intrusions. In order to access these containers directly, you must run them in development mode with the following command to open their ports:
```shell
$ cd listof
$ docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d db graphql
```
Then they can be accessed at the following addresses:
* GraphiQL Documentation: `http://localhost:5433/graphiql`
* PostgreSQL database `host: localhost`, `port: 5432`
