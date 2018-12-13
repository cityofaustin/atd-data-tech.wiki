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

Delete exceeding amount of files from a folder. Under the directory:


### Docker

start docker

```
sudo systemctl start docker
```

view all images

```
sudo docker images
```

show running containers

```
sudo docker ps
```

show all containers

```
sudo docker ps -a
```

build image from Dockerfile

```
docker build --no-cache -t my-docker-image-name .
```

run docker container in interactive mode and mount local volume inside container:

```
sudo docker run -it -v /home/liangz:/app --rm -w /app/transportation-data-deploy atddocker/tdp bash    
```

close a container:

```
sudo `which  docker-compose` restart
```

### Amazon AWS

connect to prod 

```
ssh -i  "atd-transportation-data-ec2-01.pem" ec2-user@52.87.188.173
```

connect to test 

```
ssh -i "atd-transportation-data-ec2-01.pem"  ec2-user@18.209.221.101
```

### Start psql server/Instance

start psql docker container:

```
sudo docker run --rm  -it --name psql -p 5432:5432 postgres bash
```

enter a running psql container

```
sudo docker exec -it  psql /bin/bash
```

start a psql session  inside the docker 

```
psql -h  atd-rodeo-test-01.cg5ybcpnkj4u.us-east-1.rds.amazonaws.com -p 5432 -U  atduser -d atd01
```

restart docker container to grab new tables:

```
sudo `which  docker-compose` restart
```

### Servers


CiscoAnyConnectVPN:

162.89.0.30/Telework
 
prod

ssh publisher@atd-data01
 
new test

ssh liangz@atd-data02
 
original test

ssh liangz@atdatmsscript

