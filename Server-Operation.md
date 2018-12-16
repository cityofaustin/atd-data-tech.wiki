# Bash Commands

### Miscellaneous:

run all shell scripts inside a folder

```
for shfile in *.sh; do sudo bash ./$shfile; done
```

scp transfer files from local to remote directory:

```
scp /Users/ZWL/Documents/GitHub/transportation-data-publishing/transportation-data-publishing/config/secrets.py liangz@atdatmsscript:transportation-data-publishing/transportation-data-publishing/config/
```


# Docker

### Docker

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

### Amazon AWS

connect to instance

```
ssh -i "<rse_key_filename>"  ec2-user@<server_ip>
```

CiscoAnyConnectVPN:

162.89.0.30/Telework


