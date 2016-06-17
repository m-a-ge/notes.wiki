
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

### Linux

Ubuntu - https://docs.docker.com/engine/installation/linux/ubuntulinux/

## Docker commands

| Command | Purpose | 
|---|---|
| `docker build`	| Build a Docker image. |
| `docker run`	| Run a Docker image as a container. |
| `docker commit`	| Commit a Docker container as an image. |
| `docker tag`	| Tag a Docker image. |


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

docker search alpine

docker pull alpine:latest

docker images
```

## Docker images
Layers:
1. Pick a base image (Linux distribution, Ubuntu for example)
2. Add additional software (Python interpreter)
3. Add frameworks depended on additional software (Flask for example)
4. Configure run command
5. Configure port mapping

Docker file lists instructions to be performed on an image to produce a new layer. Each instruction corresponds to a layer:
1. `FROM ubuntu:15.10`
2. `RUN apt-get install python`
3. `RUN pip install flask`
4. `ADD app.py`
5. `EXPOSE 5000`

Dockerfile:
```
FROM ubuntu:15.10
RUN apt-get install python
RUN pip install flask
ADD app.py
EXPOSE 5000
ENTRYPOINT python app.py
```
We can put our dockerfile in a version control system and revert any changes to it or automate them.

### Search for images
```bash
docker search alpine
```

### Create an image from an existing container
Let's create a node.js app based on Alpine Linux:
```bash
docker pull alpine

docker run -i -t alpine /bin/sh
> apk update  # apk - package manager for Alpine Linux
> apk add nodejs  # installing node.js
> node --version  # verification
> mkdir average
> cd average
> apk nano
> nano average.js
...
#!/usr/bin/env node
var sum = 0;
var count = 0;
process.argv.forEach(function (val, index, array) {
  if(index > 1) {
    sum += parseInt(val);
    count++;
  }
});
console.log(sum / count);
...
> chmod +x average.js  # make it executable
> ./average.js 3 4 5  # a quick test
> hostname  # prints container id
> exit

docker commit -m 'installed node and wrote average application' 08a8cc8361ae  # commiting changes to the container

docker run YOUR_IMAGE_ID_FROM_COMMIT average/average.js 3 4 5  # running with new image id
```

### Dockerfile instructions

* FROM <image-name> — first line of Dockerfile, base for an image
* MAINTAINER <your-name> — who is responsible for supporting the image
* RUN <cmd> — run <cmd> inside the container
* CMD <cmd> — usually the last command, defines what command should be run by default when container runs 
* EXPOSE <port> — list of ports that will be listening by the container
* ENV <key> <value> — create environment variable
* ADD <path> <path> — copy file/directory inside an image (URL can be used a first argument).
* ENTRYPOINT <cmd> — <cmd> will be run when container starts (by default /bin/sh -c).
* USER <name> — change user inside container
* WORKDIR <path> — change directory inside the container
* ONBUILD [INSTRUCTION] — run the instruction only if the image is used for building another image 

### Creating images from Dockerfile
Example:
```
FROM alpine
MAINTAINER ilya.khadykin <mageofit@gmail.com>
RUN apk update && apk add nodejs
RUN mkdir average
ADD average.js average/
WORKDIR average
ENTRYPOINT ["node","average.js"]
```

#### Building an image from Dockerfile
```bash
docker build .
docker build -t ilyakhadykin/average .  # specifying name with -t
```

#### `CMD` and `ENTRYPOINT` in Dockerfile
We can overwrite commands while running the container with 'docker run`
```
FROM alpine
MAINTAINER ilya.khadykin <mageofit@gmail.com>
CMD ["ping", "google.com"]
```
#### Shell form
```
FROM alpine
MAINTAINER ilya.khadykin <mageofit@gmail.com>
CMD echo $PATH
```

```
FROM alpine
MAINTAINER ilya.khadykin <mageofit@gmail.com>
CMD ping google.com
```

We pass arguments to the container with 'docker run`
```
FROM alpine
MAINTAINER ilya.khadykin <mageofit@gmail.com>
ENTRYPOINT ["ping"]
```
#### Example
```
FROM ruby
EXPOSE 4567
ENTRYPOINT ["bundle","exec","rackup","-p","4567","--host","0.0.0.0"]
ONBUILD ADD . /
ONBUILD RUN bundle install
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

## Docker Networking

Docker runs 3 networks by default (host network is a network which host uses, bridge is an internal network):
```
NETWORK ID          NAME                DRIVER
1b6bdd696f2e        bridge              bridge
066b36dc618c        host                host
a32ce4ad6468        none                null
```

```bash
docker network ls

docker-machine ssh default
> ifconfig

docker run -d -P --net none --name no-network-app rickfast/hello-oreilly-http
docker exec -i -t no-network-app /bin/sh
> ifconfig
```

### User Defined Networks
By create our own networks we can isolate containers even more.
```bash
docker network create --driver bridge my-network
```
#### Docker DNS in User Defined Networks
```bash
docker network create --driver bridge dns-test

docker network ls

docker run -d --net dns-test --name dns-test-app rickfast/oreilly-dns-test
docker run alpine wget -qO- dns-test-app:4567  # wget: bad address 'dns-test-app:4567'
docker run --net dns-test alpine wget -qO- dns-test-app:4567  # You found me! My IP is 172.18.0.2
```

##### DNS Alias as additional DNS Name
```bash
docker run -d --net dns-test --name dns-test-app --net-alias dns-alias rickfast/oreilly-dns-test

docker run --net dns-test alpine wget -qO- dns-test-app:4567  # still works
docker run --net dns-test alpine wget -qO- dns-alias:4567  # also works
```

## Data Volumes
ClusterHQ (https://clusterhq.com/) - Container data managment for the entire lifecycle of your app
```bash
docker run -d -p 5984:5984 -v $(pwd)/data:/usr/local/var/lib/couchdb --name couchdb klaemo/couchdb
docker run -P alpine /bin/sh -c "apk update && apk add curl; curl -X PUT http://192.168.99.100:5984/db"  # creating db
docker run -P alpine /bin/sh -c "apk update && apk add curl; curl -H 'Content-Type: application/json' -X POST http://192.168.99.100:5984/db -d '{\"value\":\"CouchDB is awesome\"}'"  # creating document
docker run -P alpine /bin/sh -c "apk update && apk add curl; curl http://192.168.99.100:5984/db/f0b25cd18d25ea1e3c8a026012000412"  # retrieving created document
```

### Data Volume Containers
```bash
docker create -v /usr/local/var/lib/couchdb --name db-data debian:jessie /bin/true
docker ps -a

docker run -d -p 5984:5984 -v /usr/local/var/lib/couchdb --name db1 --volumes-from db-data klaemo/couchdb
docker run -d -p 5985:5985 -v /usr/local/var/lib/couchdb --name db2 --volumes-from db-data klaemo/couchdb
```

## Docker Compose
Managing a group of containers as a single unit

docker-compose.yml:
```
version "2"
services:
  kv-store-1:
    image: redis
  kv-store-2:
    image: redis
```
kv-store-1/* - containers

```
docker-compose up
docker-compose up -d
```

### Docker Compose Example: ELK Stack
Logstash collects log files and sends them to Elasticsearch
Kibana is UI which visualizes index data in Elasticsearch or quires them.
docker-compose.yml:
```
version: '2'
services:
  elasticsearch:
    image: elasticsearch:2.2.1
  kibana:
    image: kibana:4.4.2
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_URL=http://elasticsearch:9200
    depends_on:
      - elasticsearch
  logstash:
      image: logstash:2.2.2
      command: -e 'input { tcp { port => 5555 } } output { elasticsearch { hosts => ['elasticsearch:9200'] } }'
      ports:
        - "5555:5555"
      depends_on:
        - elasticsearch
```
Run the composition:
```
docker-compose up
```

### Docker Compose Example: Ruby Web App + Redis
App`s code:
```ruby
require 'sinatra'
require 'redis'

set :bind, '0.0.0.0'

configure do
  $redis = Redis.new(:host => 'redis')
end

get '/' do
  count = $redis.incr('count')

  "<h1>Hello World!</h1>"\
  "<p>This page has been viewed #{count} times</p>"
end
```
Dockerfile:
```
FROM alpine
MAINTAINER ilya.khadykin <mageofit@gmail.com>
RUN apk update && apk add ruby
RUN gem install sinatra --no-ri --no-rdoc
RUN gem install redis --no-ri --no-rdoc
ADD counter.rb counter.rb
EXPOSE 4567
ENTRYPOINT ["ruby", "counter.rb"]
```
docker-compose.yml:
```
version: '2'
services:
  counter:
    build: .
    ports:
      - "4567:4567"
    depends_on:
      - redis
  redis:
    image: redis:3.0.7
```

## Docker Swarm
To keep track of available nodes you'll need key-value store, zookeeper for example.
```
docker run -d -p 2181:2181 --name zookeeper jplock/zookeeper
```

Swarm Master
```
docker run -d -p 3376:3376 --name manager -t -v /var/lib/boot2docker:/certs:ro swarm manage -H tcp://0.0.0.0:3376 --tlsverify --tlscacaert=/certs/ca.pem --tlscert=/certs/server.pem --tlskey=/certs/server-key.pem zk://192.168.99.100:2181

docker-machine create --driver virtualbox node1

eval $(docker-machine env node1)
docker run -d swarm join --addr $(docker-machine ip node1):2376 zk://192.168.100:2181

docker-machine create --driver virtualbox node2

eval $(docker-machine env node2)
docker run -d swarm join --addr $(docker-machine ip node2):2376 zk://192.168.100:2181

eval $(docker-machine env default)
export DOCKER_HOST=192.168.99.100:3376

docker run -d -P rickfast/hello-oreilly-http
docker run -d -P rickfast/hello-oreilly-http
docker run -d -P rickfast/hello-oreilly-http
```

### Overlay Network
To keep track of available nodes you'll need key-value store, zookeeper for example.
```
docker run -d -p 2181:2181 --name zookeeper jplock/zookeeper
```
Next we should create Swarm Master and nodes:
```bash
# creating swarm master using docker-machine and overlay network
docker-machine create -d virtualbox --swarm --swarm-master --swarm-discovery="zk://192.168.99.100:2181/swarm" --engine-opt="cluster-store=zk://192.168.99.100:2181/overlay" --engine-opt="cluster-advertise=eth1:2376" swarm-master

# creating node1 using the same params as swarm master
docker-machine create -d virtualbox --swarm --swarm-master --swarm-discovery="zk://192.168.99.100:2181/swarm" --engine-opt="cluster-store=zk://192.168.99.100:2181/overlay" --engine-opt="cluster-advertise=eth1:2376" node1

# creating node1 using the same params as swarm master
docker-machine create -d virtualbox --swarm --swarm-master --swarm-discovery="zk://192.168.99.100:2181/swarm" --engine-opt="cluster-store=zk://192.168.99.100:2181/overlay" --engine-opt="cluster-advertise=eth1:2376" node2

# switching to newly create swarm master
eval $(docker-machine env --swarm swarm-master)
docker network create --driver overlay overlay-net

# starting an actual application containers
docker run --name counter -p 4567:4567 -d --net=overlay-net --env="constraint:node==node1" rickfast/counter
docker run --name redis -p 4567:4567 -d --net=overlay-net --env="constraint:node==node2" redis

docker ps
```

## Logging Drivers
```
docker run --log-driver=json-file rickfast/hello-oreilly

docker run --name splunk -p 8000:8000 -p 8088:8088 -d outcoldman/splunk:6.3.3

docker run --name hello --log-driver=splunk --log-opt splunk-token=xxxx-xxx-xxxxx-xxx --log-opt splunk-url=http://192.168.99.100:8088 --log-opt splunk-sourcetype=Docker rickfast/hello-oreilly-http
```

### Restart Policies
The docker run --restart flag allows you to apply a set of rules to be followed (a so-called “restart policy”) when the container terminates.

| Policy | Description |
| ------ | ----------- |
| no	| Do not restart when container exits |
| always	| Always restart when container exits |
| on-failure[:max-retry]	| Restart only on failure |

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

### Building container for Ruby Web App with Sinatra and Redis
```bash
docker run -d -p 6379:6379 --name redis redis
```
We use container`s name in the code since we use `--link` to link several containers.
```Ruby
require 'sinatra'
require 'redis'

set :bind, '0.0.0.0'

configure do
  $redis = Redis.new(:host => 'redis')
end

get '/' do
  count = $redis.incr('count')
  
  "<h1>Hello World!</h1>"\
  "<p>This page has been viewed #{count} times</p>"
end
```

```bash
docker build -t ilyakhadykin\counter .
docker run -p 4567:4567 --link redis:redis ilyakhadykin/counter
```

# FAQ
Q: How to remove old Docker containers?
A: Use the following one-liner:
```bash
docker ps -a | grep 'weeks ago' | awk '{print $1}' | xargs --no-run-if-empty docker rm
```
Credit - http://stackoverflow.com/a/17237701 and https://twitter.com/jpetazzo/status/347431091415703552

```bash
docker rm $(docker ps -q -f status=exited)
```
Credit - http://stackoverflow.com/a/29474367

Q: How to change where Docker stores its data?

A: Stop and start the Docker daemon, specifying the new location with the `-g` flag.
```
docker daemon -g /home/dockeruser/mydocker
```
If you want to make this move permanent, you’ll need to configure your host system’s startup process accordingly.


Problem: You want a way to host your images locally.
Solution: Set up a registry server on your local network.
```bash
docker run -d -p 5000:5000 -v $HOME/registry:/var/lib/registry registry:2
```

Problem: You have a VM you want to convert to a Docker image.
Solution: Create a TAR file of your VM filesystem, using either `qemu-nbd` (available as part of the qemu-utils package on Ubuntu), tar over ssh, or another method, and use the ADD command in a Dockerfile on your TAR to create your image.
The `ADD` Dockerfile command (unlike its sibling command `COPY`) unpacks TAR files (as well as gzipped files and other similar file types) when placed in an image like this.

## References

* [Learning Docker](https://www.safaribooksonline.com/library/view/learning-docker/9781491956885/)
* [Docker in Practice](https://www.safaribooksonline.com/library/view/docker-in-practice/9781617292729/)
* [Get Started with Docker for Windows](https://docs.docker.com/windows)
* [Getting Started: FAQs](https://github.com/docker/docker-birthday-3/blob/master/tutorial.md)
* [Official Documentation](https://docs.docker.com/)