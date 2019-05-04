# Architecture Diagram
![Architecture Diagram](https://github.com/alexisrolland/listof/blob/master/doc/architecture.png)

## Components
- [Database](#database)
- [GraphQL API](#graphql-api)
- [Web Application](#web-application)
- [Web Server](#web-server)



# Database
The database of ListOf is named... `listof` and is powered by the amazing [PostgreSQL 11.0](https://www.postgresql.org). It runs in a Docker container named `listof-db` and stores its data in a Docker volume named `listof_db`. The database itself uses two sachems:
* The `base` schema stores the application meta-data about lists of values.
* The `public` schema stores the actual lists of values created by users and their data.



# GraphQL API
The GraphQL API is powered by the excellent [PostGraphile](https://www.graphile.org/postgraphile) which introspects the database schema to create queries and mutations. The GraphQL API runs into a Docker container named `listof-graphql`. It uses the default PostGraphile Docker image.



# Web Application
The web application provides a user-friendly interface to manage lists of values. It is built using [Vue.js](https://vuejs.org/) and runs in a Docker container named `listof-app`.



# Web Server
Both the web application and the GraphQL API are served using an [Nginx](https://www.nginx.com/) web server which ensures requests are sent using SSL encryption. Nginx runs in a Docker container named `listof-nginx`.