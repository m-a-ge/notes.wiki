
## Containers vs Virtual Machines

They are considered to be Operation System Virtualization with the following features:

* they are isolated user space instances;
* they give isolated view of processes, user space and file system for user or owner;
* they share host Linux kernel;

![](http://image.slidesharecdn.com/realizinglinuxcontainerslxc-140311110026-phpapp02/95/realizing-linux-containers-lxc-4-638.jpg)

## Docker Architecture 

* abstraction on container engines (libvirt, LXC etc)
* command line and HTTP API
* standardized packaging for app and libraries
* layered image format
* ecosystem of tools and services (public images repository)
* used for application deployment

Docker Engine is a client\server application

![Docker Architecture](http://southworks.com/blog/wp-content/uploads/sites/81/2015/07/docker_architecture.png)

### Docker Machine
Allows running Docker client on non-linux machines and manage remote containers

### Docker Swarm
It's a clustering tool and allows managing a group of Docker hosts as if they were a single Docker host. 
Docker Swarm API is compatible with Docker, so we can easily scale to multiple hosts.

### Docker Compose
We can containerize an application with multiple components (db, java etc) using Docker Compose (`docker-compose.yml`) and wire them together.

## Installation 

### Windows
Windows systems don't have Docker native support, thus we have to install additional software (VirtualBox) to start working with Docker.
Docker Toolbox was created to simplify this process for us, it contains the following tools:

* Docker CLI client for running Docker Engine to create images and containers
* Docker Machine so you can run Docker Engine commands from Windows terminals
* Docker Compose for running the docker-compose command
* Kitematic, the Docker GUI
* the Docker QuickStart shell preconfigured for a Docker command-line environment
* Oracle VM VirtualBox

## Docker Machine

```bash
docker-machine ls # list all available Docker hosts

eval $(docker-machine env test-host) # switch to specified host

docker-machine create --driver virtualbox test-host  # creates a new host with specified driver and hostname

docker-machine ip test-host  # shows IP address of a Docker host

docker-machine stop test-host
docker-machine start test-host

docker-machine rm test-host  # removes specified host
```

## Docker

```bash
docker ps  # lists all running containers
docker ps -a  # shows all containers including stopped ones
docker ps -l  # lists recent running containers

docker port web  # shows binding port for the 'web' container

docker run -e "HELLO=OREILLY" ubuntu /bin/bash -c export  # passing environment variable to the container

docker run ubuntu pwd
docker run -i -t ubuntu /bin/bash
docker run -d hello-world  # runs container in detach mode
docker run -d -p 4567:4567 --name container1 rickfast/hello-oreilly-http
docker run -d -p 4567:4567 --name container2 --restart unless-stopped redis

docker stop container1
docker start container1
docker restart container1

docker rm d563d18c43cb  # removes specified container
```

## Debugging

```bash
docker ps -a
docker ps -l  # last running containers

docker logs
docker logs -f

docker inspect redis
docker inspect --format='{{.NetworkSettins.IPAddress}}' redis  # Go programming language template support

docker exec -i -t redis /bin/bash  # runs a new process in the container
```

## Examples

### Run Web Application which uses Redis

```bash
docker run -d -P --name redis redis  # starting Redis in the background

docker -run --link redis -i -t ubuntu /bin/bash  # run ubuntu container and link Redis container to it
> env # shows environment variables of running ubuntu container

docker run -d --link redis --name web rickfast/oreilly-simple-web-app  # no port mapping
docker kill web
docker rm web

docker run -p 4567:4567 --link redis --name web rickfast/oreilly-simple-web-app  # with port mapping app is available from outside on port 4567

docker run -P --link redis --name web rickfast/oreilly-simple-web-app  # binds the container to any available port on the host
docker port web

docker run -d -e "REDIS_PORT_6379_TCP_ADDR=172.17.0.2" --name web -p 4567:4567 rickfast/oreilly-simple-web-app  # passing environment variable to the web container
```

### Graphite + Carbon + Statsd + Grafana

Credits - https://github.com/SamSaffron/graphite_docker

```bash
docker run -v /data/graphite:/data -e SECRET_KEY='^v#$-*9=v-(0msh$jv0l0_78=%#6$fvf&qa5ds@!%y5s#zcmo6' -p 80:80 -p 3000:3000  -p 2003:2003  -p 2004:2004 -p 7002:7002  -p 8125:8125/udp  -p 8126:8126  -d samsaffron/graphite
```

## References

* [Get Started with Docker for Windows](https://docs.docker.com/windows)