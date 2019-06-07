Some useful Docker commands for ListOf.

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
Each component runs in a dedicated container. Provide one or several Docker Compose service names in the command.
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
Provide one or several [Docker Compose service names](#run-a-specific-component) in the command.
```shell
$ cd listof

# Shut down the database and GraphQL API
$ docker-compose down db graphql
```

# Force shut down specific components
Provide one or several [Docker container names](#run-a-specific-component) in the command.
```shell
# Shut down the database and GraphQL API
$ docker rm -f listof-db listof-graphql
```

# Delete database
To delete the entire database, you can delete the Docker volume it is stored in. A new empty database will be created once you run the project again.
```shell
$ cd listof

# Shut down the database container
$ docker-compose down db

# Delete Docker volume
$ docker volume rm listof_db
```

# Delete Docker images
You must [shut down the components](#shut-down-components) for which you wish to delete the image. Provide one or several [Docker image names](#run-a-specific-component) in the command.
```shell
$ cd listof

# Shut down the database container
$ docker-compose down db

# Delete Docker image
$ docker rmi listof-db
```