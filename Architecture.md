# Architecture Diagram
![Architecture Diagram](https://github.com/alexisrolland/listof/blob/master/doc/architecture.png)

## Components
- [Database](#database)
- [GraphQL API](#graphql-api)
- [Flask API](#flask-api)
- [Web Application](#web-application)
- [Web Server](#web-server)



# Database
The database `listof` is powered by the amazing [PostgreSQL 11.0](https://www.postgresql.org). It runs in a Docker container named `listof-db` and stores its data in a Docker volume named `listof-db-volume`. The database itself uses two schemas:
* The `base` schema stores the meta data used to manage list of values in the application (user friendly names of tables and columns, permissions tables, triggers, etc...).
* The `public` schema stores the actual lists of values and their data created by users.

Note direct access to the database is restricted by default to avoid intrusions. In order to access it directly with a SQL client, you must run the container in development mode with the following command which opens the Docker container port:
```
$ cd listof
$ docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d db
```

When running the container in local development mode, the database is accessible on `host: localhost` and `port: 5432`.



# GraphQL API
GraphQL is used as a middleware on top of the database in order to facilitate CRUD operations. It is powered by the excellent [Postgraphile](https://www.graphile.org/postgraphile) which introspects the database schema to create queries and mutations. The GraphQL API runs into a Docker container named `listof-graphql`. It uses the default Postgraphile Docker image.

Note access to GraphiQL interactive documentation is restricted by default to avoid intrusions. In order to access it you must run the container in development mode with the following command which opens the Docker container port:
```
$ cd listof
$ docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d graphql
```

When running the container in local development mode, the GraphiQL interactive documentation is accessible at [http://localhost:5433/graphiql](http://localhost:5433/graphiql).



# Flask API
The Flask API is built on top of GraphQL in order to centralize custom operations performed by the application. For instance to manage authentication, encryption, etc. It is built using [Python 3.6.6](https://www.python.org) and is powered by [Flask](http://flask.pocoo.org) and [Flask-Restplus](https://flask-restplus.readthedocs.io).

The API runs in a Docker container named `listof-api`. When running the project locally, it is accessible on [https://localhost/listof/api/doc](https://localhost/listof/api/doc).



# Web Application
The web application provides a user-friendly interface to manage lists of values. It is built using [Vue.js](https://vuejs.org/) and runs in a Docker container named `listof-app`. When running the project locally, it is accessible on [https://localhost](https://localhost).



# Web Server
Both the web application and the Flask API are served using an [Nginx](https://www.nginx.com/) web server which ensures requests are sent using SSL encryption. Nginx runs in a Docker container named `listof-nginx`.