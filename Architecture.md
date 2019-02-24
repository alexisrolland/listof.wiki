# Architecture Diagram
![Architecture Diagram](https://github.com/alexisrolland/listof/blob/master/doc/architecture.png)

## Components
- [Database](#database)
- [GraphQL API](#graphql-api)
- [Web Application](#web-application)
- [Web Server](#web-server)



# Database
The database of ListOf is named... `listof` and is powered by the amazing [PostgreSQL 11.0](https://www.postgresql.org). It runs in a Docker container named `listof-db` and stores its data in a Docker volume named `listof-db-volume`. The database itself uses two schemas:
* The `base` schema stores the application data and meta-data about lists of values.
* The `public` schema stores the actual lists of values created by users and their data.

Note direct access to the database is restricted by default to avoid intrusions. In order to access it directly with an SQL client, you must run the container in development mode with the following command which opens the Docker container port:
```
$ cd listof
$ docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d db
```

When running the container in local development mode, the database is accessible on host: `localhost` and port: `5432`.



# GraphQL API
The GraphQL API is powered by the excellent [Postgraphile](https://www.graphile.org/postgraphile) which introspects the database schema to create queries and mutations. The GraphQL API runs into a Docker container named `listof-graphql`. It uses the default Postgraphile Docker image.



# Web Application
The web application provides a user-friendly interface to manage lists of values. It is built using [Vue.js](https://vuejs.org/) and runs in a Docker container named `listof-app`. When running the project locally, it is accessible on [https://localhost](https://localhost).



# Web Server
Both the web application and the GraphQL API are served using an [Nginx](https://www.nginx.com/) web server which ensures requests are sent using SSL encryption. Nginx runs in a Docker container named `listof-nginx`.