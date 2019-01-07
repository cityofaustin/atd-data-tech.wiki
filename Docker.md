# Docker

We use [Docker](http://docker.com) to manage runtime environments. Our Docker Hub is https://hub.docker.com/u/atddocker.

## Useful Commands

Start docker engine

```
sudo systemctl start docker
```

View all images

```
sudo docker images
```

Show running containers

```
sudo docker ps
```

Show all containers

```
sudo docker ps -a
```

Build image from Dockerfile

```
docker build --no-cache -t my-docker-image-name .
```

Run docker container in interactive mode and mount local volume inside container:

```
sudo docker run -it -v /home/liangz:/app --rm -w /app/transportation-data-deploy atddocker/tdp bash    
```

Start docker with [docker-compose](https://docs.docker.com/compose/):

```
sudo `which  docker-compose` restart
```