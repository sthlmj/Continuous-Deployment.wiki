## Docker commands
### Run the latest tomcat container in the background on port 9095:
`docker run -itd --rm -p 9095:8080 tomcat:latest`

Go to container on: 
`http://localhost:9095/`

### Run docker on a specific port
`docker run -p host-port:container-port`

### List all container
`docker ps`

### Inspect a container
`docker inspect #containerID`

### Go inside a container 
`docker exec -it #containerID /bin/bash`