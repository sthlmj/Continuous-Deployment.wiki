## Docker commands

### Run docker container with version tag, 8.0 in this case
`docker run image-id:8.0`

### Run docker on a specific port
`docker run -p host-port:container-port`

### Run the latest tomcat container in the background on port 9095:
`docker run -itd --rm -p 9095:8080 tomcat:latest`

Go to container on: 
`http://localhost:9095/`

### List all container
`docker ps`

### List all docker images
`docker images`

### Remove an image
`docker rmi -f #imageID`

### Stop a container
`docker stop #containerID`

### Kill a container
`docker kill #containerID`

### Inspect a container
`docker inspect #containerID`

### Go inside a container, -it is interactive terminal and /bin/bash because we're running a linux container
`docker exec -it #containerID /bin/bash`