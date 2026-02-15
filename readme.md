## Docker CLI
### docker image commands
#### list images
    docker image ls
#### pull image from registery
    docker image pull <image_name>
#### Remove image
    docker image rm <image_name>
#### inspect image
    docker image inspect <image_name>
#### show history
    docker image history <image_name>
## docker container commands
#### create container
    docker container create <image_name>
#### start container
    docker container start <id>
#### Run container
    docker run nginx
#### list containers
    docker container ls
###### List all containers
    docker container ls -a
#### stop containers
    docker container stop <id>
#### remove container
    docker container rm <id>
#### execute inside container
    docker exec -it <id> bash
#### view logs
    docker logs <id>
### docker run flags
1. `-d` : detached mode
2. `-it` : interactive mode

3. `-p` : port mapping
    Format : `-p <host_port>:<container_port>`
4. `-v` : volume mount
    Format : `-v <host_path>:<container_path>`
5. `-e` : environment variable
    Format : `-e KEY=value`
6. `--name` : Container name
7. `--network` : attach to a network
8. `--cpus` : Limit CPU usage

## Dockerfile

`FROM` : Base image

`WORKDIR` : set Working directory

`COPY` : copy files into image

`RUN` : execute command during build

`CMD` : default command when container runs

`ENTRYPOINT` : Main executable (harder to override)

`ENV` : set environment variable

`EXPOSE` : document container port

`USER` : run as specific user

`ARG` : build time variable


## Docker volume
Create volume : `docker volume create mydata`

List Volumes : `docker volume ls`

Remove Volume : `docker rm volume`

## Network Keywords
List networks : `docker network ls`

Create network : `docker network create mynet`

Inspect network : `docker network inspect mynet`

Remove network : `docker network rm mynet`


### Remove unused volumes
    docker system prune
### show disk usage
    docker system df
### show docker info
    docker info
### show version
    docker version

## docker registry
login : `docker login`

logout : `docker logout`

push image : `docker push repo/image:tag`

pull image : `docker pull repo/image:tag`

### Start services
    docker compose up
    detached 
    docker compose up -d

### Stop services
    docker compose down

### view logs
    docker compose logs

### rebuild 
    docker compose up --build

# docker
