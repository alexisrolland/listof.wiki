Setup in **production environment** is identical to development environment. Follow the steps on the page [Getting Started](/alexisrolland/listof/wiki/Getting-Started). The only difference is you should run the Docker containers with the following command. The web application JavaScript files will be minified and Docker containers will run in the back-end as daemon.

```shell
$ cd listof
$ docker-compose up -d
```