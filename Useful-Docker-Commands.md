* [Components](#components)
* [Run project](#run-project)
* [Run project in background (daemon)](#run-project-in-background-daemon)
* [Run a specific component](#run-a-specific-component)
* [List running components](#list-running-components)
* [Shut down components](#shut-down-components)
* [Shut down specific components](#shut-down-specific-components)
* [Force shut down specific components](#force-shut-down-specific-components)
* [Delete database](#delete-database)
* [Delete docker images](#delete-docker-images)

# Components
Each component runs in a dedicated Docker container.
<table>
  <tr>
    <th>
      Component
    </th>
    <th>
      Docker Compose Service
    </th>
    <th>
      Docker Image
    </th>
    <th>
      Docker Container
    </th>
  </tr>
  <tr>
    <td>
      Database
    </td>
    <td>
      db
    </td>
    <td>
      listof-db
    </td>
    <td>
      listof-db
    </td>
  </tr>
  <tr>
    <td>
      GraphQL API
    </td>
    <td>
      graphql
    </td>
    <td>
      listof-graphql
    </td>
    <td>
      listof-graphql
    </td>
  </tr>
  <tr>
    <td>
      Web App
    </td>
    <td>
      app
    </td>
    <td>
      listof-app
    </td>
    <td>
      listof-app
    </td>
  </tr>
  <tr>
    <td>
      Web Server
    </td>
    <td>
      nginx
    </td>
    <td>
      listof-nginx
    </td>
    <td>
      listof-nginx
    </td>
  </tr>
</table>

# Run project
```shell
$ cd listof

# Development mode
$ docker-compose -f docker-compose.yml -f docker-compose.dev.yml up

# Production mode
$ docker-compose up
```

# Run project in background (daemon)
```shell
$ cd listof

# Development mode
$ docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Production mode
$ docker-compose up -d
```

# Run a specific component
Provide one or several [Docker Compose service names](#components) in the command.
```shell
$ cd listof

# Development mode, runs the database and GraphQL API only
$ docker-compose -f docker-compose.yml -f docker-compose.dev.yml up db graphql

# Production mode, runs the database and GraphQL API only
$ docker-compose up db graphql
```

# List running components
```shell
$ docker ps -a
```

# Shut down components
```shell
$ cd listof
$ docker-compose down
```

# Shut down specific components
Provide one or several [Docker Compose service names](#components) in the command.
```shell
$ cd listof

# Shut down the database and GraphQL API
$ docker-compose down db graphql
```

# Force shut down specific components
Provide one or several [Docker container names](#components) in the command.
```shell
# Shut down the database and GraphQL API
$ docker rm -f listof-db listof-graphql
```

# Delete database
To delete the entire database, you can delete the Docker volume where it is stored. A new empty volume/database will be created once you run the project again. You must shut down the database components to do it.
```shell
$ cd listof

# Shut down the database container
$ docker-compose down db

# Delete Docker volume
$ docker volume rm listof_db
```

# Delete Docker images
You must shut down the components for which you wish to delete the image. Provide one or several [Docker image names](#components) in the command.
```shell
$ cd listof

# Shut down the database container
$ docker-compose down db

# Delete database Docker image
$ docker rmi listof-db
```