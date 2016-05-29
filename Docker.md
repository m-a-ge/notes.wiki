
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
