# Docker Mastery: with Kubernetes +Swarm from a Docker Captain

## Quick Start
### What is Docker?
- example Dockerfile
```docker
FROM python #starts with python layer
RUN pip install flask #new layer, installing  flask
WORKDIR /app
COPY .. # copy resources from current catalog into it's own layer
CMD python app.py
# layers together form an image
# docker build reates an image with only an application and the things we need and nothing else
```
- Docker registry - universall app distribution
- Image has a unique SHA hash
- `docker push` pushes images with all it's layers to a registry
- `docker pull` pulls an image form a registry
- `docker run my-python-app` runs container - namespace isolates images
- [Kubernetes vs. Docker](https://www.bretfisher.com/kubernetes-vs-docker/)
- [About the Open Container Initiative](https://opencontainers.org/about/overview/)
- [Lecture on Github](https://github.com/BretFisher/udemy-docker-mastery/blob/main/intro/what-is-docker/what-is-docker.md)
### Quick container run
- [Play with Docker](https://labs.play-with-docker.com/)
- [Docker Hub](https://hub.docker.com/)
- [Docker Official Images](https://docs.docker.com/docker-hub/repos/manage/trusted-content/official-images/)
- [Apache httpd image](https://hub.docker.com/_/httpd)
- [Quick Container Run](https://github.com/BretFisher/udemy-docker-mastery/blob/main/intro/quick-container-run/quick-container-run.md)

#### Playing with Docker
- Open 'Play with Docker', login, add a sesion
```
$ docker version

$ docker run -d -p 8800:80 httpd

$ curl localhost:8800
```
### Why Docker?
- [A Brief History of Containers](https://www.aquasec.com/blog/a-brief-history-of-containers-from-1970s-chroot-to-docker-2016/)
- [Why does Docker exist? (Github)](https://github.com/BretFisher/udemy-docker-mastery/blob/main/intro/why-docker/why-docker.md)

## Course Intro

- [Course Materials on Github](https://github.com/bretfisher/udemy-docker-mastery)
- ["Cloud Native DevOps" Discord](https://devops.fan/)
- [YouTube channel](https://www.youtube.com/channel/UC0NErq0RhP51iXx64ZmyVfg)
### Q&A
#### Bind for 0.0.0.0:80 failed: port is already allocated. -OR- port already in use -OR- permission denied.
This will happen if you are attempting to start a new container with a port that is already in-use on your machine. Remember in TCP/UDP, only one application/service can use a single IP+PORT at a time. This doesn’t change with containers when you use `-p`  to bind to the host IP+PORT.

**You'll need to either stop the app that's using that port, or just run your container on a different (available) port.**

First run `docker ps` to check if there are any containers using this port - if there are not; you likely have a non-Docker related application running on your machine that is using this port. Maybe IIS, maybe Apache, etc.

If you are on a Mac, you can check what is using the port with the command: `lsof -i :<port>`  

If you are on Windows, you can check what is using which port with: `netstat`  

Of course - if you don’t have a reason to specifically use the port that is throwing this error, simply run your container on another port. Remember, the syntax is `<host port>:<container port>`  , so binding to port 8888 on your host machine with a container that uses port 80, would look like: `docker container run -p 8888:80 your_image`  

#### What happened to Docker Toolbox?
It was deprecated by Docker in lieu of Docker Desktop, which now works on all editions of Windows 10/11, macOS, and Linux Desktop.  If you want a multi-node setup locally, then Multipass is a good replacement for Toolbox.

#### $(pwd) in Windows is getting an error for bind-mounts: C:\Program Files\Docker Toolbox\docker.exe: invalid reference format.
First, you should no longer be using CMD.exe (Command Prompt) or PowerShell for Docker commands, because it tends to be a lot easier to just run them from a WSL Linux (bash/zsh) command where `$(pwd)` will work. But, if you'd like more info on the "why", read on.

PowerShell has a few minor differences in command format. This is a PowerShell thing, not a docker thing. When using the shell path shortcut "pwd":

For PowerShell use: `${pwd}`

For cmd.exe "Command Prompt use: `%cd%`

bash, sh, zsh, and Docker Toolbox Quickstart Terminal use: `$(pwd)` 

Note, if you have spaces in your path, you'll usually need to quote the whole path in the docker command.

There's another issue sometimes seen, where other apps can mess up your path: https://stackoverflow.com/questions/50608301/docker-mounted-volume-adds-c-to-end-of-windows-path-when-translating-from-linux

#### I hit Ctrl-C in Windows, and the Container is still running

I recommend you use WSL Linux with bash or zsh to avoid this quirky inconsistency. If you'd like to know more, read on:

In Windows, there's a quirk with the built-in Powershell and Command Prompt terminals. They don't interpret ctrl-c the same way as Linux, Unix, and macOS. They won't shutdown the container, and you'll need to use `docker stop` commands.

#### How do I cleanup space (images etc.)?
Run prune commands https://www.udemy.com/docker-mastery/learn/v4/t/lecture/7407918?start=0

#### Bind Mount Won't Show Up In Container

This is usually a Docker for Windows issue, where you need to go into Docker Settings GUI (lower right icon) and uncheck the drive where your code is, then save, and then re-check that drive to re-apply the file sharing permissions between the Linux VM and the Windows OS.

#### Starting container process caused "exec: \"ping\": executable file not found in $PATH": unknown

That error is telling you that ping is not available in the image you’re trying to run it from. Official images have changed over time and the official nginx default image (nginx:latest) no longer has ping in it by default.  Image nginx:alpine should still have ping installed (a few of my videos show utilities like ping that are no longer in those images).

If it's a debian-based image (the default nginx) then you can also use `apt-get update && apt-get install -y iputils-ping`   inside the container to install it.

Lastly, I keep a “bunch of troubleshooting and handy admin utilities” in an image here that you can run ping from: `bretfisher/netshoot`
https://www.udemy.com/docker-mastery/learn/v4/questions/3751216  

#### Starting mysql container and running ps causes "ps: command not found"

Like above, this is the container shell telling you the binary "ps" isn't in your path, and not installed in the container. Docker changed the mysql image after the video was recorded and removed the ps utility. You can add it back in using the apt package manager.

`apt-get update && apt-get install procps`

For more info: https://stackoverflow.com/questions/26982274/ps-command-doesnt-work-in-docker-container

#### How to run two container websites on a single port in Docker or Swarm services
This is a bit more advanced, but common for production Swarms. You'll need a "reverse proxy"

https://www.udemy.com/docker-mastery/learn/v4/questions/3931678
#### Error response from daemon: pull access denied.

Double and triple-check the spelling of the image you are pulling; if you are attempting to pull a publicly hosted image - this error will not occur, but if there is a typo and Docker can’t find the image - it will expect that it is a private image and ask you to login.

Also, there are times when the config.json file gets messed up, so try docker logout && docker login. If all that still causes the same issue, try removing `~/.docker/config.json`  and then pull again.

#### Kubernetes vs. Swarm.
I have a dedicated lecture for this: 

https://www.udemy.com/course/docker-mastery/learn/lecture/15094976

#### Does this help with Docker Certified Associate?
Yes, but it’s not a study guide. Here’s the Lecture with info: https://www.udemy.com/docker-mastery/learn/v4/t/lecture/9485678?start=0

#### Ubuntu Container vs. Ubuntu OS, What's the Difference?
https://www.udemy.com/docker-mastery/learn/v4/questions/5390204

#### How to use volumes in Swarm for databases.
https://www.udemy.com/docker-mastery/learn/v4/questions/2675184

#### How do we do backups in docker?
https://www.udemy.com/docker-mastery/learn/v4/questions/2756448

#### Getting a shell in VM’s that run Docker
Workaround: https://www.udemy.com/docker-mastery/learn/v4/questions/3860412

`docker run -it --rm --privileged --pid=host justincormack/nsenter1`

macOS https://www.bretfisher.com/docker-for-mac-commands-for-getting-into-local-docker-vm/

Docker for Windows https://www.bretfisher.com/getting-a-shell-in-the-docker-for-windows-vm/

Docker Toolbox `docker-machine ssh default`

#### Windows firewalls preventing networking or bind mounts in containers
https://www.udemy.com/docker-mastery/learn/v4/questions/3258290

#### Anti-Virus Blocking file sharing in Windows
https://www.udemy.com/docker-mastery/learn/v4/questions/3442460

#### Are containers more secure than VM’s?
https://www.udemy.com/docker-mastery/learn/v4/questions/4020880

#### I have a network proxy and images won’t build
https://stackoverflow.com/questions/23111631/cannot-download-docker-images-behind-a-proxy/

#### Public vs. Private IP for Swarm advertise-addr and data-path-addr
https://www.udemy.com/docker-mastery/learn/v4/questions/3710518

#### Custom Docker Networks, macvlan and IP setting hardcoding
https://www.udemy.com/docker-mastery/learn/v4/questions/3706540

## Setting up Docker
### Installing the right Docker
- [Open Container Initiative](https://opencontainers.org/)
- [Docker Desktop](https://docs.docker.com/desktop/)
- [Local container runtimes in 2024, tools for running containers for local dev
](https://docs.google.com/spreadsheets/d/1ZT8m4gpvh6xhHYIi4Ui19uHcMpymwFXpTAvd3EcgSm4/edit?gid=0#gid=0)

- 3 major ways to run containers
  - Locally(Docker Desktop, RD)
  - Servers(Docekr Engine, K8s)
  - Paas(Cloud Run, Fargate)
  
### Instaling Docker The Fast way
#### Installing on Windows 10 and Windows 11 (any Edition)
- https://docs.docker.com/desktop/windows/install/

- This is the best experience on Windows, which uses WSL2. If you're new to WSL2, it's the best way to run Linux on Windows, and Docker Desktop will walk you through enabling it. Docker can technically still work on Hyper-V with "Windows Containers," but most of this course focuses on Linux Containers, which WSL2 is great at.

- After installing Docker Desktop for Windows. It is recommended installing a Windows Store Ubuntu for WSL2 distro and using its shell in Windows Terminal is the best CLI experience! Make sure to check your Docker Desktop settings to give it enough resources and enable all your WSL2 distros for Docker Desktop.

#### Installing on Windows 7 or Windows 8
- Docker Desktop don't work in these older versions. You'll need to use Hyper-V or install VirtualBox and manually setup a Linux VM.

#### Installing on Linux Desktop

- https://docs.docker.com/desktop/linux/install/
- Installing on Linux Server https://docs.docker.com/engine/install/

- Do *not* use your built-in default packages  apt/yum install docker.io because those packages are old and not the Official Docker-Built packages. 

- Prefer to use Docker's automated script to add their repository and install all dependencies: curl -sSL https://get.docker.com/ | sh  but you can also install in a more manual method by following specific instructions that Docker provides for your Linux distribution.

#### Use Play With Docker
- https://labs.play-with-docker.com/

- When you don't have local admin, or maybe your machine doesn't have enough resources. The best free option here is to use play-with-docker.com, which will run one or more Docker instances inside your browser, and give you a terminal to use it with. You can create multiple machines on it and even use the URL to share the session with others in a sort of collaborative experience.
### Docker for Windows: Setup and Tips
- [Install Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
  - Use WSL2 instead of Hyper-V
  - Add shortcut to desktop
  - Docker desktop / Configuration / Resources / WSL Integration - check **Enable integration with my default WSL distro**
  - Go to Windows Store and download Ubuntu for WSL
  - [Course GitHub Repo](https://github.com/BretFisher/udemy-docker-mastery)
  
### Docker for Linux Desktop: Setup and Tips
- [Install Docker Desktop on Linux](https://docs.docker.com/desktop/setup/install/linux/)
- [Course GitHub Repo](https://github.com/BretFisher/udemy-docker-mastery)
- Tips
  - point **Resources File Sharing** to `/home`.
  
### Docker for Linux Server: Setup and Tips
- [Install Docker Engine on Linux](https://docs.docker.com/engine/install/)
- Tips:
  - for installing you can also use a script.
```
curl -fsSL https:// get.docker.com -o get-docker.sh
sh get-docker.sh
```
  - command line `apt install docker-ce-cli`
  - connecting docker servers from a commandline: 
    - set DOCKER_HOST `export DOCKER_HOST=ssh://root@143.244.158.151`
    
### VS Code for DevOps, Docker and YAML Editing
- [Docker Extension Pack for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker)
- [Visual Studio Code Kubernetes Tools](https://marketplace.visualstudio.com/items?itemName=ms-kubernetes-tools.vscode-kubernetes-tools)
- [Microsoft Visual Studio Live Share](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare)
- [Visual Studio Code Remote Development Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)
## Creating and using containers
### Checking Docker install and config

```
#verified cli can talk to engine
docker version

#most config values of engine
docker info

docker

docker container run

docker run
```
- The newest format `docker <management_command> <subcommand> (options)`

### Starting a Nginx Web Server
- An Image is the application we want to run (bins, libs, source code)
- A Container is an instance of that image running as a process
- Docker's default image "registry" is called Docker Hub
(hub.docker.com)
- `run` start a new container, `start` starts existing stopped one.
```
docker container run --publish 80:80 nginx
# run in the background, terminal is not blocked
docker container run --publish 80:80 --detach nginx

docker container ls

docker container stop 690

# running containers
docker container ls

# all containers
docker container ls -a

# names are generated randomly unless we specify them
docker container run --publish 80:80 --detach --name webhost nginx

docker container ls -a

# logs for webhost container
docker container logs webhost

docker container top

# running processes in our container 
docker container top webhost

docker container --help

docker container ls -a

docker container rm 63f 690 ode

docker container ls

# removing container with 'force' option
docker container rm -f 63f

docker container ls -a
```
### What happens in 'docker container run'
1. Looks for that image locally in image cache, doesn't find anything
2. Then looks in remote image repository
3. Downloads the latest version (nginx:latest by default)
4. Creates new container based on that image and prepares to start
5. Gives it a virtual IP on a private network inside docker engine
6. Opens up port 80 on host and forwads to port 80 in container
7. Starts container by using the CMD in the image Dockerfile

```
docker container run --publish 8080:80 --name webhost -d nginx:1.11 nginx -T
```

### Container VS. VM: It's Just a Process
- [Cgroups, namespaces, and beyond: what are containers made from?](https://www.youtube.com/watch?v=sK5i-N34im8&list=PLBmVKD7o3L8v7Kl_XXh3KaJl9Qw2lyuFl)
- [Getting a Shell in the Docker for Windows Moby VM](https://www.bretfisher.com/blog/getting-a-shell-in-the-docker-for-windows-vm)
```

docker run --name mongo -d mongo

docker ps

# list processes running inside a container
docker top mongo

docker stop mongo

docker ps

docker top mongo

docker start mongo

docker ps

docker top mongo
```
### Assignment Answers: Manage Multiple Containers

```
docker container run -d -p 3306:3306 --name db -e MYSQL_RANDOM_ROOT_PASSWORD=yes mysql

docker container logs db

docker container run -d --name webserver -p 8080:80 httpd

docker ps

docker container run -d --name proxy -p 80:80 nginx

docker ps

docker container ls

docker container stop

docker ps -a

docker container ls -a

docker container rm

docker ps -a

docker image ls
```
### What's Going On In Containers: CLI Process Monitoring
- `docker container top` - process list in one container
- `docker container inspect` - details of one container config
- `docker container stats` - performance stats for all containers

```
docker container run -d --name nginx nginx

docker container run -d --name mysql -e MYSQL_RANDOM_ROOT_PASSWORD=true mysql

docker container ls

docker container top mysql

docker container top nginx

docker container inspect mysql

docker container stats --help

docker container stats

docker container ls
```
### Getting a Shell Inside Containers: No Need for SSH
- **Replacing mysql with mariadb**
``docker container run -d --name mysql -e MYSQL_RANDOM_ROOT_PASSWORD=true mariadb``
- `docker container run -it` - start new container interactively
- `docker container exec -it`- run additional command in existing
- [Package Management Essentials](https://www.digitalocean.com/community/tutorials/package-management-basics-apt-yum-dnf-pkg)

```
docker container run -help

# running with extra command bash
docker container run -it --name proxy nginx bash

docker container ls

docker container ls -a

docker container run -it --name ubuntu ubuntu

docker container ls

docker container ls -a

docker container start --help

# re-running a container
docker container start -ai ubuntu

docker container exec --help

docker container exec -it mysql bash

docker container ls

docker pull alpine

docker image ls

# gives an error
docker container run -it alpine bash

docker container run -it alpine sh
```
### Docker Networks: Concepts for Private and Public Comms in Containers
- [Format command and log output](https://docs.docker.com/engine/cli/formatting/)
- `docker container port <container>` - which ports are open for a container
- Docker has its own private virtual network "bridge"
- Each virtual network routes through NAT firewall on host IP
- All containers on a virtual network can talk to each other without -p
- Good practice is to create a network for the related applications
```
docker container run -p 80:80 --name webhost -d nginx
# shows the port mapping
docker container port webhost
# checking the json node
docker container inspect --format '{{ .NetworkSettings.IPAddress }}' webhost
```

### Change In Official Nginx Image Removes Ping
- A change in the official nginx image https://hub.docker.com/_/nginx (nginx  or nginx:latest ) removes ping
- Use `nginx:alpine` instead of `nginx`
### Docker Networks: CLI Management of Virtual Networks
- `docker network ls` - show networks
- `docker network inspect` - inspect a network
- `docker network create --driver` - create a network
- `docker network connect` - attach a network to container
- `docker network disconnect` - detach a network from container
- `--network bridge` - default Docker virtual network, which is NATed behind the  Host IP 
- `--network none` - removes eth0 and only leaves you with localhost interface in container

```
docker network ls

docker network inspect bridge

docker network ls

# creating a new network
docker network create my_app_net

docker network ls

docker network create --help

# running a container with a new network my_app_net
docker container run -d --name new_nginx --network my_app_net nginx:alpine

docker network inspect my_app_net

docker network --help

# Dynamically creates a NIC in a container on an existing virtual network
# <NETWORK_ID> <CONTAINER_ID>
docker network connect becffb3eef1c f3d08cadc1e0
	                                 			   
docker container inspect

docker network disconnect becffb3eef1c f3d08cadc1e0

docker container inspect
```
#### Docker Networks Default Security

- Create your apps so frontend/backend sit on the same Docker network
- Their inter-communication never leaves host
- All externally exposed ports closed by default
- You must manually expose via -p, which is better default security
- This get even better later with Swarm and Overlay networks

### Docker Networks: DNS and How Containers Find Each Other
-  Docker daemon has a built-in DNS server that containers use by default
- Docker defaults the hostname to the container's name, but you can also set the aliases
```
docker container ls

docker network inspect

docker container run -d --name my_nginx --network my_app_net nginx:alpine

docker container inspect my_app_net

docker container exec -it my_nginx ping new_nginx

docker container exec -it new_nginx ping my_nginx

docker network ls

docker container create --help
```
#### Docker Networks: DNS
- Containers shouldn't rely on IP's for inte-cmmunication
- DNS for friendly names is built-in if you use custom networks
- You're using custom networks right?
- This gets way easier with Docker Compose in future Section 


#### Assignment Answers: Using Containers for CLI Testing
- curl update
  - ubuntu: `apt-get update && apt-get install curl` 
  - centos: `yum update curl`
- checking a version: `curl --version`
- Assignment:
  - Use different Linux distro containers to check curl cli tool version
  - Use two different terminal windows to start bash in both centos:7
and ubuntu:14.04, using -it
  - Learn the docker container run —rm option so you can save
cleanup
  - Ensure curl is installed and on latest version for that distro
  - ubuntu: apt-get update && apt-get install curl
    - centos: yum update curl
    - Check curl --version
```
docker container run --rm -it centos:7 bash

docker ps -a

docker container run --rm -it ubuntu:14.04 bash

docker ps -a
```
#### Assignment Answers: DNS Round Robin Testing
- Elasticsearch newer versions require environment variable changes to work correctly. Older elasticsearch versions still work, but don't support Arm64 (Apple Silicon, etc).Alternatives:
  - Use an updated Elasticsearch image and limit its Java memory
  - Replace Elasticsearch with httpenv, a simple HTTP serve
- centos is no longer a supported image by Red Hat, so we can use rockylinux/rockylinux:10 as a drop-in replacement for centos.
- [Round-robin_DNS](https://en.wikipedia.org/wiki/Round-robin_DNS)
- Assignment:
  - Ever since Docker Engine 1.11, we can have multiple containers
on a created network respond to the same DNS address
  - Create a new virtual network (default bridge driver)
  - Create two containers from elasticsearch:2 image
  - Research and use —network-alias search when creating them
to give them an additional DNS name to respond to
  - Run alpine nslookup search with --net to see the two
containers list for the same DNS name
  - Run centos curl -s search:9200 with --net multiple times
until you see both "name" fields show

```
docker network create dude

# --net - network
docker container run -d --net dude --net-alias search elasticsearch:2

docker container ls

docker container run --rm -- net dude alpine nslookup search

docker container run --rm --net dude centos curl -s search:9200

docker container ls

docker container rm -f
```
##### --net-alias vs --link
- With --net-alias, one container can access the other container only if they are on the same network. In other words, in addition to --net-alias foo and --net-alias bar, you need to start both containers with --net foobar_net after creating the network with docker network create foobar_net.
- With --net-alias foo, all containers in the same network can reach the container by using its alias foo. With --link, only the linked container can reach the container by using the name foo.

## Container images. Where to find them and how to use them.
- App binaries and dependencies
- Metadata about the image data and how to run the image
- Not a complete OS. No kernel, kernel modules (e.g. driver)
- Small as one file (your app binary) like a golang static binary
- Big as a Ubuntu distro with apt and Apache, PHP and more installed

### The Mighty Hub: Using Docker Hub Registry Images

- [Docker Hub](http://hub.docker.com) 
- [List of official images](https://github.com/docker-library/official-images/tree/master/library)
- Images are tagged
- Alwayes specify an exact version of image on production

```
# list of images
docker image ls

# downloads the latest
docker pull nginx

docker pull nginx:1.11.9

docker pull nginx:1.11

docker pull nginx:1.11.9-alpine

docker image ls
```

### Images and Their Layers: Discover the Image Cache
- [storage, drivers](https://docs.docker.com/engine/storage/drivers/)
- Union file system (layers)
- Starts with an empty layer (scratch)
- Each change is an another layer
- Each layer has a unique SHA
- We never store and entire stack of image layers more than once if those layers ar ethe same
- When we start a container, docker creates another read/write layer for that container on top the image
- Image in readonly
- If we run a container and change something in a main image, the change is stored in a top (container's) layer. Main image stays unchanged. 
- Layers are not always images. They are often just layers in a image and they do not have their own SHA.

```
docker image ls

# shows layers of changes made in image
docker history nginx:latest

docker history mysql

# JSON metadata about an image
docker image inspect nginx
```

### Image Tagging and Pushing to Docker Hub
- REPOSITORY - usually a username or organisation / repository
- official repositories - they live at the root namespace of the registry, so they do not need account name in front of repo name
- `docker login <server>` - defaults to logging in Hub, but you can override by adding server url

```
docker image tag --help

docker pull mysql/mysql-server

docker image ls

# repository:tag
docker pull nginx:mainline

docker image ls

# changes repository name to bretfisher/nginx, tag will be 'latest' by default
docker image tag nginx bretfisher/nginx

docker image tag --help

docker image ls

docker image push bretfisher/nginx

docker --help

docker login

# local config
cat .docker/config.json

docker image push bretfisher/nginx

# adding a tag 'testing'
docker image tag bretfisher/nginx bretfisher/nginx:testing

docker image push bretfisher/nginx bretfisher/nginx:testing

docker image ls

docker image push bretfisher/nginx:testing

docker image ls
```


### Building Images: The Dockerfile Basics
- https://github.com/BretFisher
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- `FROM` base image
- `ENV` environment variables 
- `&&` chaining commands to reduce no of layers
- linking logs
```   
# forward request and error logs to docker log collector
&& ln -sf /dev/stdout /var/log/nginx/access.log \
&& ln -sf /dev/stderr /var/log/nginx/error.log \
```
- `EXPOSE 80` exposing port which then can be published `-p` 
- `CMD` final command which is executed every time when a container is started

```
cd dockerfile-sample-1

vim Dockerfile
```

```
#
# NOTE: THIS DOCKERFILE IS GENERATED VIA "update.sh"
#
# PLEASE DO NOT EDIT IT DIRECTLY.
#
FROM debian:bookworm-slim

LABEL maintainer="NGINX Docker Maintainers <docker-maint@nginx.com>"

ENV NGINX_VERSION   1.29.0
ENV NJS_VERSION     0.9.0
ENV NJS_RELEASE     1~bookworm
ENV PKG_RELEASE     1~bookworm
ENV DYNPKG_RELEASE  1~bookworm

RUN set -x \
    # create nginx user/group first, to be consistent throughout docker variants
    && groupadd --system --gid 101 nginx \
    && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx \
    && apt-get update \
    && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates \
    && \
    NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3"; \
    NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg; \
    export GNUPGHOME="$(mktemp -d)"; \
    found=''; \
    for NGINX_GPGKEY in $NGINX_GPGKEYS; do \
    for server in \
    hkp://keyserver.ubuntu.com:80 \
    pgp.mit.edu \
    ; do \
    echo "Fetching GPG key $NGINX_GPGKEY from $server"; \
    gpg1 --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break; \
    done; \
    test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1; \
    done; \
    gpg1 --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ; \
    rm -rf "$GNUPGHOME"; \
    apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/* \
    && dpkgArch="$(dpkg --print-architecture)" \
    && nginxPackages=" \
    nginx=${NGINX_VERSION}-${PKG_RELEASE} \
    nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE} \
    nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE} \
    nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE} \
    nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE} \
    " \
    && case "$dpkgArch" in \
    amd64|arm64) \
    # arches officialy built by upstream
    echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/mainline/debian/ bookworm nginx" >> /etc/apt/sources.list.d/nginx.list \
    && apt-get update \
    ;; \
    *) \
    # we're on an architecture upstream doesn't officially build for
    # let's build binaries from the published packaging sources
    # new directory for storing sources and .deb files
    tempDir="$(mktemp -d)" \
    && chmod 777 "$tempDir" \
    # (777 to ensure APT's "_apt" user can access it too)
    \
    # save list of currently-installed packages so build dependencies can be cleanly removed later
    && savedAptMark="$(apt-mark showmanual)" \
    \
    # build .deb files from upstream's packaging sources
    && apt-get update \
    && apt-get install --no-install-recommends --no-install-suggests -y \
    curl \
    devscripts \
    equivs \
    git \
    libxml2-utils \
    lsb-release \
    xsltproc \
    && ( \
    cd "$tempDir" \
    && REVISION="${NGINX_VERSION}-${PKG_RELEASE}" \
    && REVISION=${REVISION%~*} \
    && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz \
    && PKGOSSCHECKSUM="400593da45fc0195a01138c0c23a06059da1c6a2e26959f2c4c95fbaf63436ff211665ef01392d2b775a0133d5b57680dabe51b840a55f82e89621e84cf651d1 *${REVISION}.tar.gz" \
    && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then \
    echo "pkg-oss tarball checksum verification succeeded!"; \
    else \
    echo "pkg-oss tarball checksum verification failed!"; \
    exit 1; \
    fi \
    && tar xzvf ${REVISION}.tar.gz \
    && cd pkg-oss-${REVISION} \
    && cd debian \
    && for target in base module-geoip module-image-filter module-njs module-xslt; do \
    make rules-$target; \
    mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes" \
    debuild-$target/nginx-$NGINX_VERSION/debian/control; \
    done \
    && make base module-geoip module-image-filter module-njs module-xslt \
    ) \
    # we don't remove APT lists here because they get re-downloaded and removed later
    \
    # reset apt-mark's "manual" list so that "purge --auto-remove" will remove all build dependencies
    # (which is done after we install the built packages so we don't have to redownload any overlapping dependencies)
    && apt-mark showmanual | xargs apt-mark auto > /dev/null \
    && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; } \
    \
    # create a temporary local APT repo to install from (so that dependency resolution can be handled by APT, as it should be)
    && ls -lAFh "$tempDir" \
    && ( cd "$tempDir" && dpkg-scanpackages . > Packages ) \
    && grep '^Package: ' "$tempDir/Packages" \
    && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list \
    # work around the following APT issue by using "Acquire::GzipIndexes=false" (overriding "/etc/apt/apt.conf.d/docker-gzip-indexes")
    #   Could not open file /var/lib/apt/lists/partial/_tmp_tmp.ODWljpQfkE_._Packages - open (13: Permission denied)
    #   ...
    #   E: Failed to fetch store:/var/lib/apt/lists/partial/_tmp_tmp.ODWljpQfkE_._Packages  Could not open file /var/lib/apt/lists/partial/_tmp_tmp.ODWljpQfkE_._Packages - open (13: Permission denied)
    && apt-get -o Acquire::GzipIndexes=false update \
    ;; \
    esac \
    \
    && apt-get install --no-install-recommends --no-install-suggests -y \
    $nginxPackages \
    gettext-base \
    curl \
    && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list \
    \
    # if we have leftovers from building, let's purge them (including extra, unnecessary build deps)
    && if [ -n "$tempDir" ]; then \
    apt-get purge -y --auto-remove \
    && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; \
    fi \
    # forward request and error logs to docker log collector
    && ln -sf /dev/stdout /var/log/nginx/access.log \
    && ln -sf /dev/stderr /var/log/nginx/error.log \
    # create a docker-entrypoint.d directory
    && mkdir /docker-entrypoint.d

# COPY docker-entrypoint.sh /
# COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d
# COPY 15-local-resolvers.envsh /docker-entrypoint.d
# COPY 20-envsubst-on-templates.sh /docker-entrypoint.d
# COPY 30-tune-worker-processes.sh /docker-entrypoint.d
# ENTRYPOINT ["/docker-entrypoint.sh"]
#
EXPOSE 80

STOPSIGNAL SIGQUIT

CMD ["nginx", "-g", "daemon off;"]

```

### Building Images: Running Docker Builds

```
# building an image
docker image build -t customnginx .

docker image ls

docker image build -t customnginx .
```


### Building Images: Extending Official Images
- `WORKDIR /usr/share/nginx/html` equivalent of directory change
- `COPY index.html index.html` copy your source code to container images


```
cd dockerfile-sample-2

vim Dockerfile

docker container run -p 80:80 --rm nginx

docker image build -t nginx-with-html .

docker container run -p 80:80 --rm nginx-with-html

docker image ls

docker image tag --help

docker image tag nginx-with-html:latest bretfisher/nginx-with-html:latest

docker image ls

docker push
```
- Dockerfile

```
# this shows how we can extend/change an existing official image from Docker Hub

FROM nginx:latest
# highly recommend you always pin versions for anything beyond dev/learn

WORKDIR /usr/share/nginx/html
# change working directory to root of nginx webhost
# using WORKDIR is preferred to using 'RUN cd /some/path'

COPY index.html index.html

# I don't have to specify EXPOSE or CMD because they're in my FROM
```

### Assignment Answers: Build Your Own Dockerfile and Run Containers From It
#### Assignment: Build Your Own Image
Dockerfiles are part process workflow and part art
- Take existing Node.js app and Dockerize it
- Make Dockerfile. Build it. Test it. Push it. (rm it). Run it.
- Expect this to be iterative. Rarely do I get it right the first time.
- Details in dockerfile-assignment-1/Dockerfile
- Use the Alpine version of the official 'node' 6.x image
- Expected result is web site at http://localhost
- Tag and push to your Docker Hub account (free)
- Remove your image from local cache, run again from Hub

```Dockerfile
FROM node:6-alpine

EXPOSE 3000

RUN apk add --update tini

RUN mkdir -p /usr/src/app

WORKDIR /usr/src/app
 
COPY package.json package.json
 
RUN npm install && npm cache clean --force
  
COPY . .

CMD [ "tini", "--","node", "./bin/www" ]
```

```
cd dockerfile-assignment-1

vim Dockerfile

docker build -t testnode .

docker container run --rm -p 80:3000 testnode

docker images

docker tag --help

docker tag testnode bretfisher/testing-node

docker push --help

docker push bretfisher/testing-node

docker image ls

docker image rm bretfisher/testing-node
docker container run --rm -p 80:3000 bretfisher/testing-node

```
### Using Prune to Keep Your Docker System Clean (YouTube)
You can use "prune" commands to clean up images, volumes, build cache, and containers. Examples include:

- `docker image prune` to clean up just "dangling" images

- `docker system prune` will clean up everything you're not currently using

- The big one is usually `docker image prune -a` which will remove all images you're not using. Use `docker system df` to see space usage.

Remember each one of those commands has options you can learn with --help.

Here's a YouTube video I made about it: https://youtu.be/_4QzP7uwtvI

Lastly, realize that the Linux VM will *eventually* auto-shrink. You may not see the free space on your host OS right away, and it may take Docker a restart and some idle time before it completes a VM shrink.

## Container Lifetime & Persistent Data: Volumes, Volumes, Volumes
- [Storage](https://docs.docker.com/engine/storage/)
- [12 Fractured Apps](https://medium.com/@kelseyhightower/12-fractured-apps-1080c73d481c#.cjvkgw4b3)
- [12factorapp](https://12factor.net/)
- Containers are usually immutable and ephemeral
- "immutable infrastructure": only re-deploy containers, never change
- Volumes and Bind Mounts
- Volumes: make special location outside of container UFS
- Bind Mounts: link container path to host path

### Persistent Data: Data Volumes
- VOLUME command in Dockerfile
- Also override with docker run -v /path/in/container
- Bypasses Union File System and stores in alt location on host
- Includes it's own management commands under docker volume
- Connect to none, one, or multiple containers at once
- Not subject to commit, save, or export commands
- By default they only have a unique ID, but you can assign name
```

docker pull mariadb

docker image inspect mariadb

docker container run -d --name mysql -e MYSQL_ALLOW_EMPTY_PASSWORD=True mariadb

docker container ls

docker container inspect mysql

docker volume ls

docker volume inspect TAB COMPLETION

docker container run -d --name mysql2 -e MYSQL_ALLOW_EMPTY_PASSWORD=True mariadb

docker volume ls

docker container stop mariadb

docker container stop mysql2

docker container ls

docker container ls -a

docker volume ls

docker container rm mariadb mysql2

docker volume ls

# named volume
docker container run -d --name mysql -e MYSQL_ALLOW_EMPTY_PASSWORD=True -v mysql-db:/var/lib/mysql mariadb

docker volume ls

docker volume inspect mysql-db

docker container rm -f mysql

docker container run -d --name mysql3 -e MYSQL_ALLOW_EMPTY_PASSWORD=True -v mysql-db:/var/lib/mysql mariadb

docker volume ls

docker container inspect mysql3

# when we want to specify a driver
docker volume create --help
```


```json
 "Mounts": [
            {
                "Type": "volume",
                "Name": "27809093b25e2a86b1f1e889e96d164aae3723409990d2166e448d791f858c50",
                "Source": "/var/lib/docker/volumes/27809093b25e2a86b1f1e889e96d164aae3723409990d2166e448d791f858c50/_data",
                "Destination": "/var/lib/mysql",
                "Driver": "local",
                "Mode": "",
                "RW": true,
                "Propagation": ""
            }
        ],
```


#### Shell Differences for Path Expansion

In the next lecture, you'll learn how to share files and directories between a host and a Docker container. One of the parts of the command line you'll need to type is the host file path you want to share.

With Docker CLI, you can always use a full file path on any OS, but often you'll see me and others use a "parameter expansion" like $(pwd) which means "print working directory".

Here's the important part. Each shell may do this differently, so here's a cheat sheet for which OS and Shell your using. I'll be using `$(pwd)` on a Mac, but yours may be different!

This isn't a Docker thing, it's a Shell thing.

For PowerShell use: `${pwd}` 

For cmd.exe "Command Prompt use: %cd%

Linux/macOS bash, sh, zsh, and Windows Docker Toolbox Quickstart Terminal use: `$(pwd)` 

Note, if you have spaces in your path, you'll usually need to quote the whole path in the docker command.


### Persistent Data: Bind Mounting
- Maps a host file or directory to a container file or directory
- Basically just two locations pointing to the same file(s)
- Skips UFS, and host files overwrite any in container
- Can't use in Dockerfile, must be at container run
- ... run -v /Users/bret/stuff:/path/container (mac/linux)
- ... run -v //c/Users/bret/stuff:/path/container
(windows)
- `$(pwd)` - print out a working directory

```
cd dockerfile-sample-2

pcat Dockerfile

docker container run -d --name nginx -p 80:80 -v $(pwd):/usr/share/nginx/html nginx:alpine

docker container run -d --name nginx2 -p 8080:80 nginx:alpine

docker container exec -it nginx bash  
```


### Assignment Answers: Database Upgrades with Named Volumes
#### Assignment
- Database upgrade with containers
- Create a postgres container with named volume psql-data
using version 9.6.1
- Use Docker Hub to learn VOLUME path and versions needed to run
it
- Check logs, stop container
- Create a new postgres container with same named volume
using 9.6.2
- Check logs to validate
- (this only works with patch versions, most SQL DB's require manual commands to upgrade
DB's to major/minor versions, i.e. it's a DB limitation not a container one)

- Use postgres:15.2


- postgres needs passwords

```
docker volume create psql
docker run -d --name psql1 -e POSTGRES_PASSWORD=mypassword -v psql:/var/lib/postgresql/data postgres:15.1
docker logs psql1
docker stop psql1
docker run -d --name psql2 -e POSTGRES_PASSWORD=mypassword -v psql:/var/lib/postgresql/data postgres:15.2
docker logs psql2
docker stop psql2
```
### Assignment Answers: Edit Code Running In Containers With Bind Mounts

`docker run -p 80:4000 -v $(pwd):/site bretfisher/jekyll-serve`

#### Assignment

- Use a [Jekyll](https://jekyllrb.com/) "Static Site Generator" to start a local web server
- Don't have to be web developer: this is example of bridging the gap
between local file access and apps running in containers
- source code is in the course repo under **bindmount-sample-1**
- We edit files with editor on our host using native tools
- Container detects changes with host files and updates web server
- start container with
 `docker run -p 80:4000 -v $(pwd):/site bretfisher/jekyllserve`
- Refresh our browser to see changes
- Change the file in **_posts\** and refresh browser to see changes

## Dockerfile ENTRYPOINT
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
### Buildtime vs Runtime
- Buildtime statements affect the files in the image or how the image is built.
- Runtime statements are typically stored as metadata and affect the container.
- Some statements affect how the image is built and also change container start behavior
- Overwrite statements replace any previous use.
- Additive statements add to any previous use.
- Know your base (FROM) images. Many statement types affect downstream images.
- Understanding these effects helps troubleshoot Dockerfile and container issues.

|Buildtime "docker build"|Both| Runtime "docker run"|
|------------------------|----|---------------------|
|ADD, COPY, FROM, RUN, ONBUILD|**Additive** - These statements add to the image and can't be overwritten FROM with a second statement.  | EXPOSE, VOLUME|
|ARG| **Overwrite** - These statements replace their previous use. For key=value statements, a reused key name replaces the previous value. |STOPSIGNAL, CMD, ENTRYPOINT, HEATHCHECK|

### What is ENTRYPOINT
- ENTRYPOINT executes a command on container start.
- ENTRYPOINT is a **Runtime** statement, stored as metadata with an image.
- Only the last ENTRYPOINT in a Dockerfile is used, making it an **Overwrite** type.
- A container needs at least a CMD or an ENTRYPOINT to know how to start.
- ENTRYPOINT requires more typing to overwrite compared to CMD, so it's rarely used by itself as a replacement for CMD.
- You can overwrite ENTRYPOINT with `docker run --entrypoint "something" <image>`.
- [Entrypoint referene](https://docs.docker.com/reference/dockerfile/#entrypoint)
- [Busybox](https://busybox.net/about.html)

```
> docker run busybox

> docker inspect busybox

    "Cmd": [
                "sh"
            ],
            "Image": "",
            "Volumes": null,
            "WorkingDir": "",
            "Entrypoint": null,

> docker run -it busybox
  whoami
  ps
  ls /bin
  hostname
  date
  exit
> docker build -t hostname .
> docker run hostname
> docker run hostname date
> docker build -t entryhostname .
> docker run entryhostname
> docker run entryhostname date
> docker inspect entryhostname
> docker run --help
> docker run --entrypoint date entryhostname
```

- dockerfiles\entrypoint\entrypoint-1

```
FROM busybox:latest

ENTRYPOINT ["hostname"]

```
- **ENTRYPOINT** complements **CMD**
- Use CMD by default

### Using ENTRYPOINT and CMD together
- [MySQL Docker Hub Image](https://hub.docker.com/_/mysql)
- [SIGINT, SIGTERM, and SIGKIL](https://eitca.org/cybersecurity/eitc-is-lsa-linux-system-administration/linux-processes/process-signals/examination-review-process-signals/explain-the-difference-between-sigint-sigterm-and-sigkill-signals-in-linux/)
- [PIDs in Linux and Unix](https://en.wikipedia.org/wiki/Process_identifier)
- [Docker Blog: Choosing between RUN, CMD, and ENTRYPOINT](https://www.docker.com/blog/docker-best-practices-choosing-between-run-cmd-and-entrypoint/)
- If both ENTRYPOINT and CMD are set, they combine into a single command on container start.
- For CLI tools, use ENTRYPOINT to set the base executable, while CMD should provide default arguments.
- CMD can be easily overridden at docker run without replacing the ENTRYPOINT.
- For pre-launch scripts, ENTRYPOINT should set the script, and CMD should set the final process.
- ENTRYPOINT shell scripts should use exec “$@” to pass execution (PID 1) to the CMD.
- example 1

```
FROM ubuntu:latest

RUN apt-get update && \
	apt-get install -y --no-install-recommends \
	curl \
	&& rm -rf /var/lib/apt/lists/*
	
ENTRYPOINT ["curl"]

CMD ["--help"]	
```
- example 2

```
ENTRYPOINT ["httping", "-Y"]

CMD ["--version"]
```
- example running a script
```
ENTRYPOINT ["./startup.sh"]
CMD ["python", "app.py"]
```
- another process will be started if we add `exec "$@"'`
 
 ### Shell vs Exec Form
 - [(Docs) Shell and Exec Form](https://docs.docker.com/reference/dockerfile/#shell-and-exec-form)
- [(Docs) How CMD and ENTRYPOINT](https://docs.docker.com/reference/dockerfile/#understand-how-cmd-and-entrypoint-interact)
- [(Docs) The SHELL statement](https://docs.docker.com/reference/dockerfile/#shell)
- [(Docs) ENTRYPOINT Examples](https://docs.docker.com/reference/dockerfile/#entrypoint)
- [Crazy ENTRYPOINT, CMD, and SHELL examples](https://dev.to/rimelek/constructing-commands-to-run-in-docker-containers-2g2i)
- The RUN, ENTRYPOINT, and CMD instructions can be specified in shell form or exec form.
- Shell form will inject `/bin/sh -c` at the beginning of the command.
- Overwrite the shell that Docker injects with the SHELL statement, e.g. `SHELL ["/bin/bash", "-c"]`
- Shell form is needed for variable substitution, chaining commands, piping output, I/O redirection.
- Exec form (JSON syntax) runs the command without a shell.
- Exec form ensures ENTRYPOINT/CMD binary is PID 1 and receives signals.
- Exec form still passes ENVs from Dockerfile to processes started with ENTRYPOINT, CMD, and RUN.
- Don’t mix forms between ENTRYPOINT and CMD, or [weird things happen](https://docs.docker.com/reference/dockerfile/#understand-how-cmd-and-entrypoint-interact).
- General advice for which form to use:
    - RUN: Use Shell by default.
    - ENTRYPOINT: Always Exec, or CMD can’t be used.
    - CMD: Use Exec by default, but sometimes Shell Form is needed for shell features.
    - ENTRYPOINT + CMD: Always use Exec to avoid [weird edge cases](https://docs.docker.com/reference/dockerfile/#understand-how-cmd-and-entrypoint-interact).
    
- Exec form:
```
ENTRYPOINT["startup.sh"]
CMD ["python", "server.py"]
```
- Shell form:
```
SHELL["/bin/sh", "-c"]
```


```
# use 
SHELL["/bin/sh", "-c"]
# or
SHELL["powershell", "-command"]
```
  
### Assignment 1: Create CLI Utilities
#### Cmatrix
- Dockerfile
```
FROM alpine:latest

RUN apk add --no-cache cmatrix

ENTRYPOINT ["cmatrix"]

CMD ["-abs","-C", "red"]
```
- Running
```
docker run -it cmatrix

# or

docker run -it --entrypoint sh cmatrix
```
#### ApacheBench
- Dockerfile
```
FROM ubuntu:latest

RUN apt-get update && \
	apt-get install -y apache2-utils && \ 
	rm -rf /var/lib/apt/lists/*

ENTRYPOINT ["ab"]

CMD ["-n", "10", "-c", "2", "https://www.bretfisher.com/"]
```
### Assignment 2: Startup Scripts
```
FROM python:slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

VOLUME "/app/data"

ENTRYPOINT ["./docker-entrypoint.sh"]

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Docker Compose: The Multi-Container Tool
- [Compose file reference](https://docs.docker.com/reference/compose-file/)
- [Compose Releases](https://github.com/docker/compose/releases)
- [YAML](https://yaml.org/)
- Configures relationships between containers
- Saves our docker container run settings in easy-to-read file
- Creates one-liner developer environment startups
- Comprised of 2 things:
1. YAML-formatted file that describes our solution options for:
  - containers
  - networks
  - volumes
2. A CLI tool docker-compose used for local dev/test
automation with those YAML files

#### docker-compose.yml
- Compose YAML format has it's own versions: 1, 2, 2.1, 3, 3.1
- YAML file can be used with docker-compose command for
local docker automation or..
- With docker directly in production with Swarm (as of v1.13)
- docker-compose --help
- docker-compose.yml is default filename, but any can be
used with docker-compose -f

#### docker-compose CLI
- CLI tool comes with Docker for Windows/Mac, but separate
download for Linux
- Not a production-grade tool but ideal for local development and test
- Two most common commands are
  - docker-compose up # setup volumes/networks and start all containers
  - docker-compose down # stop all containers and remove cont/vol/net
- If all your projects had a Dockerfile and docker-compose.yml
then "new developer onboarding" would be:
  - git clone github.com/some/software
  - docker-compose up

#### Template
```yaml
# version isn't needed as of 2020 for docker compose CLI. 
# All 2.x and 3.x features supported
# Docker Swarm still needs a 3.x version
# version: '3.9'

services:  # containers. same as docker run
  servicename: # a friendly name. this is also DNS name inside network
    image: # Optional if you use build:
    command: # Optional, replace the default CMD specified by the image
    environment: # Optional, same as -e in docker run
    volumes: # Optional, same as -v in docker run
  servicename2:

volumes: # Optional, same as docker volume create

networks: # Optional, same as docker network create
```
- Example 1
```
# version isn't needed as of 2020 for docker compose CLI. 
# All 2.x and 3.x features supported
# version: '2'

# same as 
# docker run --name jekyll -p 80:4000 -v $(pwd):/site bretfisher/jekyll-serve

services:
  jekyll:
    image: bretfisher/jekyll-serve
    volumes:
      - .:/site
    ports:
      - '80:4000'
```
- Example 2

```
# version isn't needed as of 2020 for docker compose CLI. 
# All 2.x and 3.x features supported
# version: '2'

services:

  wordpress:
    image: wordpress
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: mysql
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: example
      WORDPRESS_DB_PASSWORD: examplePW
    volumes:
      - ./wordpress-data:/var/www/html

  mysql:
    # we use mariadb here for arm support
    # mariadb is a fork of MySQL that's often faster and better multi-platform
    image: mariadb
    environment:
      MYSQL_ROOT_PASSWORD: examplerootPW
      MYSQL_DATABASE: wordpress
      MYSQL_USER: example
      MYSQL_PASSWORD: examplePW
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:

```
- Exmaple 3
```
version: '3.9'
# NOTE: This example only works on x86_64 (amd64)
# Percona doesn't yet publish arm64 (Apple Silicon M1) or arm/v7 (Raspberry Pi 32-bit) images

services:
  ghost:
    image: ghost
    ports:
      - "80:2368"
    environment:
      - URL=http://localhost
      - NODE_ENV=production
      - MYSQL_HOST=mysql-primary
      - MYSQL_PASSWORD=mypass
      - MYSQL_DATABASE=ghost
    volumes:
      - ./config.js:/var/lib/ghost/config.js
    depends_on:
      - mysql-primary
      - mysql-secondary
  proxysql:
    # image only works on x86_64 (amd64)
    image: percona/proxysql
    environment: 
      - CLUSTER_NAME=mycluster
      - CLUSTER_JOIN=mysql-primary,mysql-secondary
      - MYSQL_ROOT_PASSWORD=mypass
   
      - MYSQL_PROXY_USER=proxyuser
      - MYSQL_PROXY_PASSWORD=s3cret
  mysql-primary:
    # image only works on x86_64 (amd64)
    image: percona/percona-xtradb-cluster:5.7
    environment: 
      - CLUSTER_NAME=mycluster
      - MYSQL_ROOT_PASSWORD=mypass
      - MYSQL_DATABASE=ghost
      - MYSQL_PROXY_USER=proxyuser
      - MYSQL_PROXY_PASSWORD=s3cret
  mysql-secondary:
    # image only works on x86_64 (amd64)
    image: percona/percona-xtradb-cluster:5.7
    environment: 
      - CLUSTER_NAME=mycluster
      - MYSQL_ROOT_PASSWORD=mypass
   
      - CLUSTER_JOIN=mysql-primary
      - MYSQL_PROXY_USER=proxyuser
      - MYSQL_PROXY_PASSWORD=s3cret
    depends_on:
      - mysql-primary

```

### Basic Compose Commands
- [Docker Compose Releases](https://github.com/docker/compose/releases)
- [What to use: docker-compose or single node swarm?](https://github.com/BretFisher/ama/discussions/146)
- Example **docker-compose.yml**

```
# version isn't needed as of 2020 for docker compose CLI. 
# All 2.x and 3.x features supported
#version: '3.9'

services:
  proxy:
    image: nginx:1.23 # this will use the latest version of 1.23
    ports:
      # NOTE: if port 80 is already in use on your host, this won't work
      # in that case, change to any high port, like '8000:80'
      # and then use http://localhost:8000 to access the proxy
      - '80:80' # expose 80 on host and sent to 80 in container
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf
  web:
    image: httpd:2  # this will use the latest apache v2

```
- Running

```
udemy-docker-mastery-main\compose-sample-2> docker compose up
[+] Running 14/14
 ✔ web Pulled                                                                                                      3.6s
   ✔ 26c307b5e35a Already exists                                                                                   0.0s
   ✔ c271d17baba2 Pull complete                                                                                    0.4s
   ✔ 4f4fb700ef54 Pull complete                                                                                    0.4s
   ✔ 04951bf53bdd Pull complete                                                                                    0.6s
   ✔ 2c2b87df2933 Pull complete                                                                                    1.6s
   ✔ c4a216db6600 Pull complete                                                                                    1.7s
 ✔ proxy Pulled                                                                                                    5.8s
   ✔ f03b40093957 Pull complete                                                                                    3.4s
   ✔ 0972072e0e8a Pull complete                                                                                    3.9s
   ✔ a85095acb896 Pull complete                                                                                    3.9s
   ✔ d24b987aa74e Pull complete                                                                                    3.9s
   ✔ 6c1a86118ade Pull complete                                                                                    3.9s
   ✔ 9989f7b33228 Pull complete 
```
- `docker compose up -d` running in the background
- `docker compose logs`
- `docker compose --help`
- `docker compose ps`
- `docker compose top`
- `docker compose down`

### Assignment: Build a Compose File For a Multi-Container Project

```yaml
version: '2'
services:
  drupal:
    image: drupal:9
    volumes:
      - drupal-modules:/var/www/html/modules
      - drupal-profiles:/var/www/html/profiles
      - drupal-sites:/var/www/html/sites
      - drupal-themes:/var/www/html/themes
    ports:
      - 8080:80
    restart: always    
  postgres:
    image: postgres:14
    environment: 
      - POSTGRES_PASSWORD=mypassword
    volumes:
      - psql:/var/lib/postgresql/data
    restart: always

volumes:
  drupal-modules:
  drupal-profiles:
  drupal-sites:
  drupal-themes:
```
### Adding Image Building to Compose Files
- [Compose Build Specification](https://docs.docker.com/reference/compose-file/build/)
- Compose can build custom images: `docker compose up`
- Rebuild with: `docker compose build`

```
# version isn't needed as of 2020 for docker compose CLI. 
# All 2.x and 3.x features supported
# version: '2'

# based off compose-sample-2, only we build nginx.conf into image
# uses sample HTML static site from https://startbootstrap.com/themes/agency/

services:
  proxy:
    build:
      context: .
      dockerfile: nginx.Dockerfile
    # note we don't require an image name here, because we're building
    # a new image and compose automatically tags it with the service name
    # but if you want to hardcode the name to something differnt, you can set it
    image: nginx-custom
    ports:
      - '80:80'
  web:
    image: httpd
    volumes:
      - ./html:/usr/local/apache2/htdocs/
``` 

- `docker compose down --rmi local` - removing built images 

### Compose Assignment 2: Compose for Image Building
- MariaDB settings:
  - MARIADB_ROOT_PASSWORD
  - MARIADB_DATABASE
  - MARIADB_USER
  - MARIADB_PASSWORD
- [MariaDB Docker Hub](https://hub.docker.com/_/mariadb)
- Dockerfile
```
FROM drupal:9

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
    git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /var/www/html/themes

RUN git clone --branch 8.x-4.x --single-branch --depth 1 https://git.drupalcode.org/project/bootstrap.git \
    && chown -R www-data:www-data bootstrap

WORKDIR /var/www/html
```
- docker-compose
```
# version isn't needed as of 2020 for docker compose CLI. 
# All 2.x and 3.x features supported
# version: '2'
# NOTE: move this answer file up a directory so it'll work

services:

  drupal:
    image: custom-drupal
    build: .
    ports:
      - "8080:80"
    volumes:
      - drupal-modules:/var/www/html/modules
      - drupal-profiles:/var/www/html/profiles       
      - drupal-sites:/var/www/html/sites      
      - drupal-themes:/var/www/html/themes
 
  postgres:
    image: postgres:14
    environment:
      - POSTGRES_PASSWORD=mypasswd
    volumes:
      - drupal-data:/var/lib/postgresql/data

volumes:
  drupal-data:
  drupal-modules:
  drupal-profiles:
  drupal-sites:
  drupal-themes:

```
## Swarm Intro and Creating a 3-Node    Swarm Cluster

- [Docker 1.12 Swarm Mode Deep Dive Part 1: Topology](https://www.youtube.com/watch?v=dooPhkXT9yI)
- [Docker 1.12 Swarm Mode Deep Dive Part 2: Orchestration](https://www.youtube.com/watch?v=_F6PSP-qhdA)
- [Heart of the SwarmKit: Topology Management](https://speakerdeck.com/aluzzardi/heart-of-the-swarmkit-topology-management)
- [Heart of the SwarmKit: Store, Topology & Object Model](https://www.youtube.com/watch?v=EmePhjGnCXY)
- [thesecretlivesofdata.com](https://thesecretlivesofdata.com/raft/)

### Swarm Mode: Built-In Orchestration
- Swarm Mode is a clustering solution built inside Docker
- Not related to Swarm "classic" for pre-1.12 versions
- Added in 1.12 (Summer 2016) via SwarmKit toolkit
- Enhanced in 1.13 (January 2017) via Stacks and Secrets
- Not enabled by default, new commands once enabled
  - docker swarm
  - docker node
  - docker service
  - docker stack
  - docker secret 
  
### Create a First Service and Scale it
- [Deploy services to a swarm](https://docs.docker.com/engine/swarm/services/)

```
docker info
 Swarm: inactive
 
docker swarm init
Swarm initialized: current node (sosat3ts4olba8y6s702cmtev) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-4stpm6upyt2qcn4c42hqdknzcvwlks2fpcc5o23g9p7fo2vre8-79so4w2vmb0rr1c5fr2dosj1t 192.168.65.3:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions. 
```

- `docker swarm init` - initiates the swarm
   - Lots of PKI and security automation
   - Root Signing Certificate created for our Swarm
   - Certificate is issued for first Manager node
   - Join tokens are created
- Raft database created to store root CA, configs and secrets
   - Encrypted by default on disk (1.13+)
   - No need for another key/value system to hold orchestration/secrets
   - Replicates logs amongst Managers via mutual TLS in "control plane"
   

```
docker node ls
ID                            HOSTNAME         STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
sosat3ts4olba8y6s702cmtev *   docker-desktop   Ready     Active         Leader           27.3.1


docker service --help

Usage:  docker service COMMAND

Manage Swarm services

Commands:
  create      Create a new service
  inspect     Display detailed information on one or more services
  logs        Fetch the logs of a service or task
  ls          List services
  ps          List the tasks of one or more services
  rm          Remove one or more services
  rollback    Revert changes to a service's configuration
  scale       Scale one or multiple replicated services
  update      Update a service
```

```
docker service create alpine ping 8.8.8.8
86szbd1yitdxry2t7y0xrclxs
overall progress: 1 out of 1 tasks
1/1: running   [==================================================>]
verify: Service 86szbd1yitdxry2t7y0xrclxs converged

docker service ls
ID             NAME                MODE         REPLICAS   IMAGE           PORTS
86szbd1yitdx   priceless_maxwell   replicated   1/1        alpine:latest


docker service ps priceless_maxwell
ID             NAME                  IMAGE           NODE             DESIRED STATE   CURRENT STATE           ERROR     PORTS
jql7g5tzht0i   priceless_maxwell.1   alpine:latest   docker-desktop   Running         Running 2 minutes ago
PS C:\Users\tommi\IT-Learning\Courses\udemy-docker-mastery-with-kubernetes-and-swarm>


docker service update 86szbd1yitdx --replicas 3
86szbd1yitdx
overall progress: 3 out of 3 tasks
1/3: running   [==================================================>]
2/3: running   [==================================================>]
3/3: running   [==================================================>]
verify: Service 86szbd1yitdx converged
```
- Help
```
docker service update --help

Usage:  docker service update [OPTIONS] SERVICE

Update a service

Options:
      --args command                       Service command args
      --cap-add list                       Add Linux capabilities
      --cap-drop list                      Drop Linux capabilities
      --config-add config                  Add or update a config file on
                                           a service
      --config-rm list                     Remove a configuration file
      --constraint-add list                Add or update a placement
      
```
- Docker Swarm will try to re-run failing container
```
docker container rm -f priceless_maxwell.1.jql7g5tzht0itl489ac34goho
priceless_maxwell.1.jql7g5tzht0itl489ac34goho      


docker service ps priceless_maxwell                                 es\udemy-docker-mastery-with-kubernetes-and-swarm>
ID             NAME                      IMAGE           NODE             DESIRED STATE   CURRENT STATE                ERROR                         PORTS
nrj6hin0ieh0   priceless_maxwell.1       alpine:latest   docker-desktop   Running         Running about a minute ago   
jql7g5tzht0i    \_ priceless_maxwell.1   alpine:latest   docker-desktop   Shutdown        Failed about a minute ago    "task: non-zero exit (137)"
moxe109fc09v   priceless_maxwell.2       alpine:latest   docker-desktop   Running         Running 9 minutes ago        
578gr57at1k6   priceless_maxwell.3       alpine:latest   docker-desktop   Running         Running 9 minutes ago 
```
- To remove the containers we need remove the whole service

```
docker service rm priceless_maxwell
priceless_maxwell 

docker container ls
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

### Creating 3-Node Swarm Cluster
- [How to Add SSH Keys to New or Existing Droplets](https://docs.digitalocean.com/products/droplets/how-to/add-ssh-keys/)
- [Docker Swarm Firewall Ports](https://www.bretfisher.com/blog/docker-swarm-firewall-ports)
- [How To Configure Custom Connection Options for your SSH Client](https://www.digitalocean.com/community/tutorials/how-to-configure-custom-connection-options-for-your-ssh-client)
- [Deprecated and retired Docker products and features](https://docs.docker.com/retired/)
- [DigitalOcean](https://www.digitalocean.com/?refcode=ee97875d52fa)
- Creating 3-Node Swarm: Host Options
  - A. play-with-docker.com
    - Only needs a browser, but resets after 4 hours
  - B. docker-machine + VirtualBox
    - Free and runs locally, but requires a machine with 8GB memory
  - C. Digital Ocean + Docker install
    - Most like a production setup, but costs $5-10/node/month while learning
    - Use my referral code in section resources to get $10 free
    - D. Roll your own
      - docker-machine can provision machines for Amazon, Azure, DO, Google,etc.
      - Install docker anywhere with get.docker.com
      
#### Play with Docker
```
docker-machine create node1

docker-machine create node2

docker-machine create node3
```
####  Digital Ocean
- Create Droplets
- Select: **Ubuntu**
- Select the closest datacenter
- Name the Droplets: Node1, Node2, Node3
- install Docker

#### Setup Swarm
```
# on node1
docker swarm init --advertise-addr <public IP address of digital ocean host>
```
- Copy `docker swarm join` command and use it on the nodes 2 and 3

- `docker node update --role manager node2` - sets a swarm node2 as a manager
- `docker swarm join-token manager` - joining to a swarm as a manager
- `docker service create --replicas 3 alpine ping 8.8.8.8` - create 3 containers in a swarm
- `docker service ls`
- `docker node ps`
- `docker service ps <service name>`

## Swarm Basic Features
### Scaling out with Overlay Networking
- Overlay Multi-Host Networking
  - Just choose --driver overlay when creating network
  - For container-to-container traffic inside a single Swarm
  - Optional IPSec (AES) encryption on network creation
  - Each service can be connected to multiple networks
  - (e.g. front-end, back-end)
  
```
docker network create --driver overlay mydrupal

docker service create --name psql --network mydrupal -e POSTGRES_PASSWORD=mypass postgress

docker service create --name drupal --network mydrupal -p 80:80 drupal

watch docker service ls

docker service ps drupal
```

### Scaling out with Routing Mesh
- [Use Swarm mode routing mesh](https://docs.docker.com/engine/swarm/ingress/)
- Routing Mesh
  - Routes ingress (incoming) packets for a Service to proper Task
  - Spans all nodes in Swarm
  - Uses IPVS from Linux Kernel
  - Load balances Swarm Services across their Tasks
  - Two ways this works:
  - Container-to-container in a Overlay network (uses VIP)
  - External traffic incoming to published ports (all nodes listen)
  - This is stateless load balancing
  - This LB is at OSI Layer 3 (TCP), not Layer 4 (DNS)
  - Both limitation can be overcome with:
  - Nginx or HAProxy LB proxy, or:
  - Docker Enterprise Edition, which comes with built-in L4 web
proxy
  
```
docker service create --name search --replicas 3 -p 9200:9200 elasticsearch:2

docker service ps search 

curl localhost:9200
```
### Assignment: Create a Multi-Service Multi-Node Web App
```
docker network create -d overlay backend

docker network create -d overlay frontend

docker service create --name vote -p 80:80 --network frontend --replicas 2 bretfisher/examplevotingapp_vote

docker service create --name redis --network frontend --replicas 1 redis:3.2

docker service create --name worker  --network frontend --network backend bretfisher/examplevotingapp_worker

docker service create --name db --network backend -e POSTGRES_HOST_AUTH_METHOD=trust --mount type=volume,source=db-data,target=/var/lib/postgresql/data postgres:9.4

docker service create --name result --network backend -p 5001:80 bretfisher/examplevotingapp_result

docker service ls

docker service logs worker
```
### Swarm Stacks and Production Grade Compose
- [compose or single node swarm](https://github.com/BretFisher/ama/discussions/146)
- In 1.13 Docker adds a new layer of abstraction to Swarm called
Stacks
- Stacks accept Compose files as their declarative definition for
services, networks, and volumes
- We use `docker stack deploy` rather then docker service create
- Stacks manages all those objects for us, including overlay network
per stack. Adds stack name to start of their name
- New **deploy:** key in Compose file. Can't do **build:**
- Compose now ignores deploy:, Swarm ignores **build:**
- **docker-compose** cli not needed on Swarm server

```yaml
version: "3.9"
services:
  redis:
    image: redis:alpine
    networks:
      - frontend
  db:
    image: postgres:13
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - backend
    environment:
      - POSTGRES_HOST_AUTH_METHOD=trust
    deploy:
  vote:
    image: bretfisher/examplevotingapp_vote
    ports:
      - "5000:80"
    networks:
      - frontend
    deploy:
      mode: global
  result:
    image: bretfisher/examplevotingapp_result
    ports:
      - "5001:80"
    networks:
      - backend
  worker:
    image: bretfisher/examplevotingapp_worker
    networks:
      - frontend
      - backend
    deploy:
      mode: global
networks:
  frontend:
  backend:
volumes:
  db-data:

```

```
docker stack deploy -c example-voting-app-stack.yml voteapp

docker stack ls

docker stack ps voteapp

docker stack services voteapp
```

### Secrets Storage for Swarm
- Easiest "secure" solution for storing secrets in Swarm
- What is a Secret?
  - Usernames and passwords
  - TLS certificates and keys
  - SSH keys
  - Any data you would prefer not be "on front page of news"
- Supports generic strings or binary content up to 500Kb in size
- Doesn't require apps to be rewritten
- As of Docker 1.13.0 Swarm Raft DB is encrypted on disk
- Only stored on disk on Manager nodes
- Default is Managers and Workers "control plane" is TLS + Mutual Auth
- Secrets are first stored in Swarm, then assigned to a Service(s)
- Only containers in assigned Service(s) can see them
- They look like files in container but are actually in-memory fs
- `/run/secrets/<secret_name> or /run/secrets/
<secret_alias>`
- Local docker-compose can use file-based secrets, but not secure

### Using Secrets in Swarm Services
- [Manage sensitive data with Docker secrets](https://docs.docker.com/engine/swarm/secrets/)

```
docker secret create psql_user psql_user.txt

echo "myDBpassWORD" | docker secret create psql_pass -

docker secret ls
```
- Only services and containers assigned to the secrets have access

```
docker service create --name psql --secret psql_user --secret psql_pass -e POSTGRES_PASSWORD_FILE=/run/secrets/psql_pass -e POSTGRES_USER_FILE=/run/secrets/psql_user postgres

docker service ps psql

docker exec -it psql.1.cscswefwf bash 

# ls /run/secrets/ 

# cat /run/secrets/psql_user
```
- `docker service update --secret-rm` - removing a secret. Causes restarting a container.

### Using Secrets with Swarm Stacks
- [Secrets](https://docs.docker.com/reference/compose-file/secrets/)

```
docker service create --name search --replicas 3 -p 9200:9200 elasticsearch:2
```
- docker-compose.yml

```yaml
version: "3.9"

services:
  psql:
    image: postgres
    secrets:
      - psql_user
      - psql_password
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/psql_password
      POSTGRES_USER_FILE: /run/secrets/psql_user

secrets:
  psql_user:
    file: ./psql_user.txt
  psql_password:
    file: ./psql_password.txt

```

```
docker stack deploy -c docker-compose.yml mydb

docker secret ls

# removing the stack
docker stack rm db
```

### Assignment: Create a Stack with Secrets
- docker-compose.yml
```
version: '3.1'

services:

  drupal:
    image: drupal:8.2
    ports:
      - "8080:80"
    volumes:
      - drupal-modules:/var/www/html/modules
      - drupal-profiles:/var/www/html/profiles       
      - drupal-sites:/var/www/html/sites      
      - drupal-themes:/var/www/html/themes
 
  postgres:
    image: postgres:14
    environment:
      - POSTGRES_PASSWORD=/run/secrets/psql-pw
    secrets:
      - psql-pw
    volumes:
      - drupal-data:/var/lib/postgresql/data

volumes:
  drupal-data:
  drupal-modules:
  drupal-profiles:
  drupal-sites:
  drupal-themes:

secrets:
  psql-pw:
    external: true
      
```

```
echo "efefewfewf" | docker secret create psql-pw -
docker stack deploy -c docker-compose.yml drupal

docker stack ps drupal
```

## Swarm App Lifecycle
### Full App Lifecycle: Dev, Build and Deploy With a Single Compose Design
- [Extend your Compose file](http://docs.docker.com/compose/how-tos/multiple-compose-files/extends/#multiple-compose-files)
- [Use Compose in production](https://docs.docker.com/compose/how-tos/production/)

- Single set of Compose files for:
  - Local `docker-compose up` CI environment
  - Remote `docker stack deploy` production environment
  - Note: `docker-compose -f a.yml -f b.yml config`
mostly works
  - Note: Compose extends: doesn't work yet in Stacks
  - Fast moving part of toolset. Expect this to change/fix.
  
#### Example: swarm-stack-3
- Files:
  - docker-compose.yml - default file
  - docker-compose.override.yml - always read by docker
  - docker-compose.test.yml,  docker-compose.test.yml - if we want to use those files for ovewritting we need specify it. They are not loaded by default.
  
```
# default files are loaded
docker compose up -d

# loading test configuration
docker compose  -f docker-compose.yml -f docker-compose.test.yml up -d


# merging  2 files and printing prod configuration
docker compose  -f docker-compose.yml -f docker-compose.prod.yml config
```

### Service Updates: Changing Things In Flight
- [docker service update](https://docs.docker.com/reference/cli/docker/service/update/)
- Provides rolling replacement of tasks/containers in a service
- Limits downtime (be careful with "prevents" downtime)
- Will replace containers for most changes
- Has many, many cli options to control the update
- Create options will usually change, adding -add or -rm to them
- Includes rollback and healthcheck options
- Also has scale & rollback subcommand for quicker access
- docker service scale web=4 and docker service rollback web
- A stack deploy, when pre-existing, will issue service updates

#### Swarm Update Examples
- Just update the image used to a newer version
  - `docker service update --image myapp:1.2.1 <servicename>`
- Adding an environment variable and remove a port
  - `docker service update --env-add NODE_ENV=production --publish-rm 8080`
- Change number of replicas of two services
  - `docker service scale web=8 api=6`
  
#### Swarm Updates in Stack Files
- Just edit the YAML file, then
  - `docker stack deploy -c file.yml <stackname>`
  

```
docker service create -p 8088:80 --name web nginx:1.13.7

docker service scale web=5

docker service update --image nginx:1.13.6 web

docker service update --publish-rm 8088 --publish-add 9090:80 nginx:1.13.6 web

# forces to replace the tasks
docker service update --force web

# removing the service
docker service rm web
```

### Healthchecks in Dockerfiles
- [php-docker-good-defaults](https://github.com/BretFisher/php-docker-good-defaults)
- [Compose file reference](https://docs.docker.com/reference/compose-file/#healthcheck)
- [HEALTHCHECK](https://docs.docker.com/reference/dockerfile#healthcheck)
- **HEALTHCHECK** was added in 1.12
- Supported in Dockerfile, Compose YAML, docker run, and
Swarm Services
- Docker engine will exec's the command in the container
- (e.g. curl localhost)
- It expects **exit 0** (OK) or **exit 1** (Error)
- Three container states: starting, healthy, unhealthy
- Much better then "is binary still running?"
- Not a external monitoring replacement
- Healthcheck status shows up in docker container ls
- Check last 5 healthchecks with docker container inspect
- Docker run does nothing with healthchecks
- Services will replace tasks if they fail healthcheck
- Service updates wait for them before continuing

#### Docker Run Example

```
docker run \
--health-cmd="curl -f localhost:9200/_cluster/health || false" \
--health-interval=5s \
--health-retries=3 \
--health-timeout=2s \
--health-start-period=15s \
elasticsearch:2
```

####  Dockerfile Examples

- Options for healthcheck command
  - --interval=DURATION (default: 30s)
  - --timeout=DURATION (default: 30s)
  - --start-period=DURATION (default: 0s) (17.09+)
  - --retries=N (default: 3)
- Basic command using default options
  - HEALTHCHECK curl -f http://localhost/ || false
- Custom options with the command
  - HEALTHCHECK --timeout=2s --interval=3s --retries=3 \
  - CMD curl -f http://localhost/ || exit 1

#### Nginx Dockerfile
- Static website running in Nginx, just test default URL

```
FROM nginx:1.13
HEALTHCHECK --interval=30s --timeout=3s \
CMD curl -f http://localhost/ || exit 1
```

#### PHP Nginx Dockerfile

- PHP-FPM running behind Nginx, test the Nginx and FPM status URLs

```
FROM your-nginx-php-fpm-combo-image
# don't do this if php-fpm is another container
# must enable php-fpm ping/status in pool.ini
# must forward /ping and /status urls from nginx to php-fpm
HEALTHCHECK --interval=5s --timeout=3s \
CMD curl -f http://localhost/ping || exit 1
```

####  Postgres Dockerfile

- Use a PostgreSQL utility to test for ready state

```
FROM postgres
# specify real user with -U to prevent errors in log
HEALTHCHECK --interval=5s --timeout=3s \
CMD pg_isready -U postgres || exit 1
```

#### Compose/Stack Files

```
version: "2.1" (minimum for healthchecks)
services:
web:
image: nginx
healthcheck:
test: ["CMD", "curl", "-f", "http://localhost"]
interval: 1m30s
timeout: 10s
retries: 3
start_period: 1m #version 3.4 minimum

```
#### Example
- Plain container
```
docker container run --name p1 -d postgres

docker container ls

docker container run --name p2 -d --health-cmd="pg_isready -U postgres || exit 1"  postgres

docker container ls

docker container inspect p2


```
- Service
```
# no healthcheck
docker service create --name p1 postgres

# with a healthcheck
docker service create --name p2 --health-cmd="pg_isready -U postgres || exit 1"  postgres

```
## Container Registries: Image Storage and Distribution
### Docker Hub: Digging Deeper
- [Dockerhub](https://hub.docker.com/)
#### Container Registries
- An image registry needs to be part of your container plan
- More Docker Hub details including auto-build
- How Docker Store (store.docker.com) is different then Hub
- How Docker Cloud (cloud.docker.com) is different then Hub
- Use new Swarms feature in Cloud to connect Mac/Win to
Swarm
- Install and use Docker Registry as private image store
- 3rd Party registry options

#### Docker Hub
- The most popular public image registry
- It's really Docker Registry plus lightweight image building
- Let's explore more of the features of Docker Hub
- Link GitHub/BitBucket to Hub and auto-build images on
commit
- Chain image building together

#### Docker Store
- Download Docker "Editions"
- Find certified Docker/Swarm plugins and commercial certified
images

#### Docker Cloud: CI/CD and Server Ops
- Web based Docker Swarm creation/management
- Uses popular cloud hosters and bring-your-own-server
- Automated image building, testing, and deployment
- More advanced then what Docker Hub does for free
- Includes an image security scanning service

### Understanding Docker Registry
- [Mirror the Docker Hub library](https://docs.docker.com/docker-hub/image-library/mirror/)
- [Distribution Registry](https://distribution.github.io/distribution/)
- [Garbage collection](https://distribution.github.io/distribution/about/garbage-collection/)

#### Running Docker Registry
- A private image registry for your network
- Part of the docker/distribution GitHub repo
- The de facto in private container registries
- Not as full featured as Hub or others, no web UI, basic auth
only
- At its core: a web API and storage system, written in Go
- Storage supports local, S3/Azure/Alibaba/Google Cloud, and
OpenStack Swift
- Look in section resources for links to:
  - Secure your Registry with TLS
  - Storage cleanup via Garbage Collection
  - Enable Hub caching via "--registry-mirror"
  

### Run a Private Docker Registry
- Run the registry image on default port 5000
- Re-tag an existing image and push it to your new registry
- Remove that image from local cache and pull it from new
registry
- Re-create registry using a bind mount and see how it stores
data
- "Secure by Default": Docker won't talk to registry without
HTTPS
- Except, localhost (127.0.0.0/8)
- For remote self-signed TLS, enable "insecure-registry" in engine

```
docker container run -d -p 5000:5000 --name registry registry

docker pull hello-world

docker run hello-world

# tagging it to let docker deamon know where to put an image
docker tag hello-world 127.0.0.1:5000/hello-world
# pushes to a local registry
docker push 127.0.0.1:5000/hello-world

docker image remove 127.0.0.1:5000/hello-world

docker pull 127.0.0.1:5000/hello-world

# removing our registry

docker container kill registry

docker container rm registry

# starting with a volume 
docker container run -d -p 5000:5000 --name registry -v $(pwd)/registry-data:/var/lib/registry registry

tree registry-data
```
- [Docker registry for Linux Part 1](https://training.play-with-docker.com/linux-registry-part1/)
- [Docker registry for Linux Parts 2 & 3](https://training.play-with-docker.com/linux-registry-part2/)
- [Play with Docker Classroom](https://training.play-with-docker.com/)

### Using Docker Registry With Swarm
- Works the same way as localhost
- Because of Routing Mesh, all nodes can see 127.0.0.1:5000
- Remember to decide how to store images (volume driver)
- NOTE: All nodes must be able to access images
- ProTip: Use a hosted SaaS registry if possible

```
docker service create --name registry --publish 5000:5000 registry

docker service ps registry

docker pull hello-world

docker tag hello-world 127.0.0.1:5000/hello-world

docker push 127.0.0.1:5000/hello-world

docker pull nginx

docker tag nginx 127.0.0.1:5000/nginx

docker push 127.0.0.1:5000/nginx

docker service create --name nginx -p 80:80 --replicas 5 --detach=false 127.0.0.1:5000/nginx

docker service ps nginx

```
- [Awesome Docker](https://github.com/veggiemonk/awesome-docker#hosting-images-registries)
- [Docker Swarm 2020 Project Update: DevOps and Docker Live Show (Ep 74)](https://www.youtube.com/watch?v=L5N43aQQArw&t=223s)
- [Everything You Thought You Already Knew About Orchestration](https://www.youtube.com/watch?v=Qsv-q8WbIZY)

## What and Why of Kubernetes
-[Production-Grade Container Orchestration](https://kubernetes.io/)
-[Kubernetes WiKi](https://en.wikipedia.org/wiki/Kubernetes)
### What is Kubernetes?
- Kubernetes = popular container orchestrator
- Container Orchestration = Make many servers act like one
- Released by Google in 2014, maintained by large community
- Runs on top of Docker (usually) as a set of APIs in containers
- Provides API/CLI to manage containers across servers
- Many clouds provide it for you
- Many vendors make a "distribution" of it
### Why Kubernetes
- [Kubernetes Partners](https://kubernetes.io/partners/#conformance)
- Review "Swarm Mode: Built-In Orchestration"
- Orchestration: Next logical step in journey to faster DevOps
- First, understand why you *may* need orchestration
- Not every solution needs orchestration
- Servers + Change Rate = Benefit of orchestration
- Then, decide which orchestrator
- If Kubernetes, decide which distribution
- cloud or self-managed (Rancher, OpenShift,
Canonical, VMware Tanzu)
- Don't usually need pure upstream "vanilla

### Kubernetes or Swarm
- Review "Swarm Mode: Built-In Orchestration"
-  Kubernetes and Swarm are both container orchestrators
- Both are solid platforms but Kubernetes has more vendor backing
- Swarm: Easier to deploy/manage
- Kubernetes: More features and flexibility
- What's right for you? Understand both and know
your requirements
#### Advantages of Swarm
- Comes with Docker, single vendor container platform
- Easiest orchestrator to deploy/manage yourself
- Follows 80/20 rule, 20% of features for 80% of use cases
- Runs anywhere Docker does:
- local, cloud, datacenter
- ARM, Windows, 32-bit
- Secure by default
- Easier to troubleshoot

#### Advantages of Kubernetes
- Clouds will deploy/manage Kubernetes for you
- Infrastructure vendors are making their own distributions
- Widest adoption and community
- Flexible: Covers widest set of use cases
- "Kubernetes first" vendor support
- "No one ever got fired for buying IBM"
- Picking solutions isn't 100% rational
- Trendy, will benefit your career
- CIO/CTO Checkbox

## Kubernetes Architecture and Install
### Kubernetes Architecture
- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/#master-components)
#### System Parts
- Kubernetes: The whole orchestration system, aka "cluster"
  - Short names: Written K8s. Sounds like "k-eights" or "kates"
- Kubectl: CLI to configure Kubernetes and manage apps
  - Sounds, like "cube control" or "cube cuttle"
- Node: Single server in the Kubernetes cluster
- Kubelet: Kubernetes agent running on nodes
- Control Plane: The management nodes
  - Includes services that manage the cluster
  - Includes API server, scheduler, controller
manager, etcd, and more
- ETCD - configuration
- API - the way we talk to the cluster
- Scheduler - wher, how your containers are placed
- Controller Manager - watches a state of the whole cluster
- CoreDNS
- Node
  - Node neads an agent running (Kubelet)
  - Kube-proxy to contol the networking
  
### Kubernetes local install
- Kubernetes is a series of containers, CLI's, and configurations
- Many ways to install. Let's focus on easiest for learning
- Docker Desktop: Enable in settings
  - Sets up everything inside Docker's existing Linux VM
- Rancher Desktop: In case you can't use Docker Desktop
- Your Own Linux Host or VM: MicroK8s or K3s
  - Installs Kubernetes right on the OS
- [Minikube - releases](https://github.com/kubernetes/minikube/releases/)
- [Microk8s](https://github.com/canonical/microk8s)
- [Install Tools](https://kubernetes.io/docs/tasks/tools/#install-kubectl-on-windows)
- [killercoda.com](https://killercoda.com/)

#### Docker Desktop
- Configures Kubernetes Control Plane on top of Docker runtime
- Manages kubectl install and certs for connecting to K8s API
- Easily install, disable, and remove from Docker GUI
#### Rancher Desktop
- Similar feature set to Docker Desktop
- Usually chosen when you can't run Docker Desktop
- Be sure to enable dockerd (moby) and Kubernetes in settings
#### MicroK8s
- Installs Kubernetes (without Docker Engine) directly on Linux
- Uses snap (rather then apt or yum) for install
- Control the MicroK8s service via microk8s commands
- kubectl accessible via microk8s kubectl
- Add CoreDNS for services to work
  - microk8s enable dns
- Add an alias to your shell (.bash_profile)
  - alias kubectl="microk8s kubectl"
  
### Kubernetes Container Abstractions
- Pod: one or more containers running together on one Node
  - Basic unit of deployment. Containers are always in pods
- Controller: For creating/updating pods and other objects
  - Many types of Controllers inc. Deployment, ReplicaSet,
StatefulSet, DaemonSet, Job, CronJob, etc.
- Service: network endpoint to connect to a pod
- Namespace: Filtered group of objects in cluster
- Secrets, ConfigMaps, and more
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)

## Kubectl run, create and apply
- [Kubectl](https://kubernetes.io/docs/reference/kubectl/)
### Creating a Pod with kubectl
- [Kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [Kubectl for Docker Users](https://kubernetes.io/docs/reference/kubectl/docker-cli-to-kubectl/)
- [Command line tool (kubectl)](https://kubernetes.io/docs/reference/kubectl/)
- [cheatography.com/](https://cheatography.com/tag/docker/)
- [Kubectl Cheat Sheet](https://cheatography.com/deleted-44122/cheat-sheets/kubectl/)
- [Kubernetes (k8s) Cheat Sheet](https://cheatography.com/gauravpandey44/cheat-sheets/kubernetes-k8s/)
- Two ways to deploy Pods (containers): Via commands, or via YAML
- Pods - Kuberntes concept, layer of abstractions which wraps containers with the same IP and the deployment
- You create Pod(s) (via CLI, YMAL, or API). Kubernetes then creates the containers inside it.
- **kubelet** tells the container runtime to create containers for you
- Every type of resource to run containers uses Pods
```
# Are we working?
> kubectl version

>minikube start

# Run a pod of the nginx web server!
> kubectl run my-nginx --image nginx

# List the pods
>kubectl get pods

# See all objects
> kubectl get all

NAME           READY   STATUS    RESTARTS   AGE
pod/my-nginx   1/1     Running   0          12s

## This is always listed!!
NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   64d
```
### First deployment with kubectl create
- [Using kubectl to Create a Deployment](https://kubernetes.io/docs/tutorials/kubernetes-basics/deploy-app/deploy-intro/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- Deployment creates ReplicaSet (for each new deployment type)
- ReplicaSet controller will create Pods

```
# create a Deployment of the nginx web server!
# does n
> kubectl create deployment my-nginx --image nginx

deployment.apps/my-nginx created

# list the pod
>kubectl get pods

NAME                        READY   STATUS    RESTARTS   AGE
my-nginx-56d6f5dd87-vw2jb   1/1     Running   0          113s
# see all objects

> kubectl get all

NAME                            READY   STATUS    RESTARTS   AGE
pod/my-nginx-56d6f5dd87-vw2jb   1/1     Running   0          2m23s

NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   65d

NAME                       READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/my-nginx   1/1     1            1           2m23s

NAME                                  DESIRED   CURRENT   READY   AGE
replicaset.apps/my-nginx-56d6f5dd87   1         1         1       2m23s


# Remove the single Pod and the Deployment
> kubectl delete pod my-nginx
> kubectl delete deployment my-nginx
```

### Scaling ReplicaSets
- [ReplicaSet Docs](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

```
# Start a new deployment for one replica/pod
> kubectl create deployment my-apache --image httpd

deployment.apps/my-apache created

#  Check our resource status
> kubectl get all

NAME                            READY   STATUS    RESTARTS   AGE
pod/my-apache-dcf6f9587-2xqwl   1/1     Running   0          64s

NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   65d

NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/my-apache   1/1     1            1           64s

NAME                                  DESIRED   CURRENT   READY   AGE
replicaset.apps/my-apache-dcf6f9587   1         1         1       64s

# Let's scale it up with another pod
> kubectl scale deploy/my-apache --replicas 2

deployment.apps/my-apache scaled

> kubectl get all

# 2 pods are running
NAME                            READY   STATUS    RESTARTS   AGE
pod/my-apache-dcf6f9587-2xqwl   1/1     Running   0          12m
pod/my-apache-dcf6f9587-5wzkv   1/1     Running   0          6m50s

NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   65d

NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/my-apache   2/2     2            2           12m

NAME                                  DESIRED   CURRENT   READY   AGE
replicaset.apps/my-apache-dcf6f9587   2         2         2       12m


# those are the same command
# deploy = deployment = deployments
```
#### What scalling did
- kubectl scale will *change* the deployment/my-apache record
- ConfigurationManager will see that **only** replica count has changed
- It will change the number of pods in ReplicaSet
- Scheduler sees a new pod is requested, assigns a node
- Kubelet sees a new pod, tells container runtime to start httpd

### Changes to Kubectl Run
#### Creating Pods vs. Deployments in 1.18+
Starting in version 1.18 (released March 2020), the kubectl run command only does one thing: create single pods. There were many reasons for this, but the big ones were to reduce the complexity of how the run command worked and to move other resource creation to the kubectl create command. The idea is that kubectl run is now similar to docker run. It creates a single pod, where docker run creates a single container.

- Create a single pod in 1.18+

`kubectl run nginx --image nginx`

- Create a single pod with a custom command in 1.18+

`kubectl run pingpong --image alpine --command -- ping 1.1.1.1`

- Create a deployment in 1.18+

`kubectl create deployment nginx --image nginx`

- Create a deployment with a custom command in 1.18+

`kubectl create deployment pingpong --image alpine -- ping 1.1.1.1`

Notice the double dash -- which separates the kubectl command options from the COMMAND you want to override when starting the containers.

Also notice that `run` requires the `--command -- <cmd> <arg>` while the `create deployment` just needs `-- <cmd> <arg>` at the end.

For more info on the create deployment options, check out the help at `kubectl create deployment --help`

## Inspecting Kubernetes
### Inspecting Resources with Get
```
# List our common resources (in the default namespace)
> kubectl get all
NAME                            READY   STATUS    RESTARTS   AGE
pod/my-apache-dcf6f9587-2xqwl   1/1     Running   0          172m
pod/my-apache-dcf6f9587-5wzkv   1/1     Running   0          166m

NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   65d

NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/my-apache   2/2     2            2           172m

NAME                                  DESIRED   CURRENT   READY   AGE
replicaset.apps/my-apache-dcf6f9587   2         2         2       172m

> kubectl get deploy/my-apache
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
my-apache   2/2     2            2           173m

# (if missing my-apache, then recreate)
> kubectl create deployment my-apache --image httpd --replicas 2

# Show more with a "wide" output
> kubectl get deploy/my-apache -o wide
NAME        READY   UP-TO-DATE   AVAILABLE   AGE    CONTAINERS   IMAGES   SELECTOR
my-apache   2/2     2            2           3h4m   httpd        httpd    app=my-apache

# Display everything about a resource in YAML
> kubectl get deploy/my-apache -o yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "1"
  creationTimestamp: "2026-11-26T11:09:06Z"
  generation: 2
  labels:
    app: my-apache
  name: my-apache
  namespace: default
  resourceVersion: "176064"
```

### Inspecting Resources with Describe
- `kubectl describe` gives more information: 
  - Deployment summary
  - ReplicaSet status
  - Pod template
  - Old/New ReplicaSet names
  - Deployment Events
  
```
# Show formatted details about the deployment, including events
> kubectl describe deploy/my-apache

Name:                   my-apache
Namespace:              default
CreationTimestamp:      Thu, 26 Nov 2026 12:09:06 +0100
Labels:                 app=my-apache
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=my-apache
Replicas:               2 desired | 2 updated | 2 total | 2 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=my-apache
  Containers:
   httpd:
    Image:         httpd
    Port:          <none>
    Host Port:     <none>
    Environment:   <none>
    Mounts:        <none>
  Volumes:         <none>

> kubectl get pods
NAME                        READY   STATUS    RESTARTS   AGE
my-apache-dcf6f9587-2xqwl   1/1     Running   0          4h51m
my-apache-dcf6f9587-5wzkv   1/1     Running   0          4h45m

# Show details about a pod, including events
> kubectl describe pod/my-apache-dcf6f9587-2xqwl
Name:             my-apache-dcf6f9587-2xqwl
Namespace:        default
Priority:         0
Service Account:  default
Node:             minikube/192.168.49.2
Start Time:       Thu, 26 Nov 2026 12:09:06 +0100
Labels:           app=my-apache
                  pod-template-hash=dcf6f9587
Annotations:      <none>
Status:           Running
IP:               10.244.0.16
IPs:
  IP:           10.244.0.16
Controlled By:  ReplicaSet/my-apache-dcf6f9587
```
#### Inspecting Nodes
- A typical workflow of "high level" to "low level" details

```
# List all our clusters nodes
> kubectl get nodes
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   65d   v1.37.0

# List just our node, with more details
> kubectl get node/minikube -o wide
NAME       STATUS   ROLES           AGE   VERSION   INTERNAL-IP    EXTERNAL-IP   OS-IMAGE                         KERNEL-VERSION                              CONTAINER-RUNTIME
minikube   Ready    control-plane   65d   v1.37.0   192.168.49.2   <none>        Debian GNU/Linux 12 (bookworm)   6.18.58.1-microsoft-standard-WSL2 (amd64)   containerd://2.3.4

# Describe the node
> kubectl describe node/minikube
Name:               minikube
Roles:              control-plane
Labels:             beta.kubernetes.io/arch=amd64
                    beta.kubernetes.io/os=linux
                    kubernetes.io/arch=amd64
                    kubernetes.io/hostname=minikube
                    kubernetes.io/os=linux
```
### Watching Resources
- Current commands give us a point-in-time status
- On Linux, we might use a watch kubectl get pods command
- But kubectl has -w (--watch) built-in!

```
# Watch a command (without needing watch)
# Watches what is changing with the pods in real time
> kubectl get pods -w
NAME                        READY   STATUS    RESTARTS   AGE
my-apache-dcf6f9587-2xqwl   1/1     Running   0          6h26m
my-apache-dcf6f9587-5wzkv   1/1     Running   0          6h20m

# In a separate tab/window
> kubectl delete pod/my-apache-dcf6f9587-2xqwl

# Watch the pod get re-created
# See all recent events
> kubectl get events

# Watch for only future events
# deleting a pod for testing in another window!!!
> kubectl get events --watch-only
LAST SEEN   TYPE     REASON    OBJECT                          MESSAGE
0s          Normal   Killing   pod/my-apache-dcf6f9587-2xqwl   Stopping container httpd
0s          Normal   SuccessfulCreate   replicaset/my-apache-dcf6f9587   Created pod: my-apache-dcf6f9587-jkpl8
0s          Normal   Scheduled          pod/my-apache-dcf6f9587-jkpl8    Successfully assigned default/my-apache-dcf6f9587-jkpl8 to minikube
0s          Normal   Pulling            pod/my-apache-dcf6f9587-jkpl8    Pulling image "httpd"
0s          Normal   Pulled             pod/my-apache-dcf6f9587-jkpl8    Successfully pulled image "httpd" in 792ms (793ms including waiting). Image size: 45328379 bytes.
0s          Normal   Created            pod/my-apache-dcf6f9587-jkpl8    Container created
0s          Normal   Started            pod/my-apache-dcf6f9587-jkpl8    Container started
```

### Container Logs in Kubernetes
- [System Logs](https://kubernetes.io/docs/concepts/cluster-administration/system-logs/)
- [Logging Architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/)
- [Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
- [Loki - Git](https://github.com/grafana/loki)
- [Elastic-stack](https://www.elastic.co/elastic-stack/)
- [Stern - Git](https://github.com/stern/stern)

```
# Get a container's logs (picks a random replica, first container only)
> kubectl logs deploy/my-apache

 # Follow new log entries, and start with the latest log line
> kubectl logs deploy/my-apache --follow --tail 1
Found 2 pods, using pod/my-apache-dcf6f9587-5wzkv
[Fri Nov 27 10:11:23.280312 2026] [core:notice] [pid 1:tid 1] AH00094: Command line: 'httpd -D FOREGROUND'



# Get a specific container's logs in a pod
> kubectl logs pod/my-apache-xx-yy -c httpd

> kubectl get pods
NAME                        READY   STATUS    RESTARTS       AGE
my-apache-dcf6f9587-5wzkv   1/1     Running   1 (140m ago)   25h
my-apache-dcf6f9587-jkpl8   1/1     Running   1 (140m ago)   18h

> kubectl get pods
NAME                        READY   STATUS    RESTARTS       AGE
my-apache-dcf6f9587-5wzkv   1/1     Running   1 (148m ago)   25h
my-apache-dcf6f9587-jkpl8   1/1     Running   1 (148m ago)   19h

# -c - container name in my pod
> kubectl logs pod/my-apache-dcf6f9587-5wzkv -c httpd
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 10.244.0.5. Set the 'ServerName' directive globally to suppress this message
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 10.244.0.5. Set the 'ServerName' directive globally to suppress this message
[Fri Nov 27 10:11:23.279787 2026] [mpm_event:notice] [pid 1:tid 1] AH00489: Apache/2.4.71 (Unix) configured -- resuming normal operations
[Fri Nov 27 10:11:23.280312 2026] [core:notice] [pid 1:tid 1] AH00094: Command line: 'httpd -D FOREGROUND'

# Get logs of all containers in a pod
> kubectl logs pod/my-apache-dcf6f9587-5wzkv --all-containers
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 10.244.0.5. Set the 'ServerName' directive globally to suppress this message
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 10.244.0.5. Set the 'ServerName' directive globally to suppress this message
[Fri Nov 27 10:11:23.279787 2026] [mpm_event:notice] [pid 1:tid 1] AH00489: Apache/2.4.71 (Unix) configured -- resuming normal operations
[Fri Nov 27 10:11:23.280312 2026] [core:notice] [pid 1:tid 1] AH00094: Command line: 'httpd -D FOREGROUND'

> kubectl describe deploy my-apache
Name:                   my-apache
Namespace:              default
CreationTimestamp:      Thu, 26 Nov 2026 12:09:06 +0100
Labels:                 app=my-apache

# Get multiple pods logs
> kubectl logs -l app=my-apache
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 10.244.0.5. Set the 'ServerName' directive globally to suppress this message
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 10.244.0.5. Set the 'ServerName' directive globally to suppress this message

```
## Exposing Kubernetes Ports
- **kubectl expose** creates a service for existing pods
- A service is a stable address for pod(s)
- If we want to connect to pod(s), we need a service
- **CoreDNS** allows us to resolve services by name
- There are different types of services
  - ClusterIP
  - NodePort
  - LoadBalancer
  - ExternalName
  
- [Service - docs](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Services - tutorial](https://kubernetes.io/docs/tutorials/services/)

### Service Types
- ClusterIP (default) 
  - Only availablein a Cluster
  - Single, internal virtual IP allocated
  - Only reachable from within cluster (nodes and pods)
  - Pods can reach service on apps port number
- NodePort
  - High port allocated on each node
  - Port is open on every node’s IP
  - Anyone can connect (if they can reach node)
  - Other pods need to be updated to this port
- These services are always available in Kubernetes
- LoadBalancer
  - Controls a LB endpoint external to the cluster
  - Only available when infra provider gives you a LB (AWS ELB, etc)
  - Creates NodePort+ClusterIP services, tells LB to send to NodePort
- ExternalName
  - Adds CNAME DNS record to CoreDNS only
  - Not used for Pods, but for giving pods a DNS name to use for something outside Kubernetes
  
### MicroK8s and DNS for Services
Internal cluster DNS isn't a "mandatory required feature" of Kubernetes. It's not required like the other parts (etcd, API, scheduler, controller manager, and kubelet).

The standard DNS used in Kubernetes is [the CoreDNS project](https://coredns.io/), and is usually installed as part of your Kubernetes distribution because you can't use Kubernetes Service resources without it. In order to talk from one Pod to another pod, you usually need a Service endpoint, and that requires friendly DNS names, which require CoreDNS to resolve inside the cluster network. Services are used in every cluster.

However, MicroK8s tries to be as minimal as possible on a default install (hence the name), requiring one extra step to install CoreDNS. If you're using MicroK8s, you'll need to enable DNS now in order to continue with this course:

```
microk8s enable dns
```

To check the status of all features/add-in's in MicroK8s:

```
microk8s status
```

For more MicroK8s info, there's [the getting started guide](https://microk8s.io/docs/getting-started), and [the command reference](https://canonical.com/microk8s/docs/command-reference).


### Creating a ClusterIP Services
- [Using a Service to Expose Your App](https://kubernetes.io/docs/tutorials/kubernetes-basics/expose/expose-intro/)

```
# Open two shell windows so we can watch this
> kubectl get pods -w
NAME                     READY   STATUS    RESTARTS   AGE
httpenv-b9b9c86d-xfpjn   0/1     Pending   0          0s
httpenv-b9b9c86d-xfpjn   0/1     Pending   0          0s
httpenv-b9b9c86d-xfpjn   0/1     ContainerCreating   0          0s
httpenv-b9b9c86d-xfpjn   0/1     ContainerCreating   0          1s
httpenv-b9b9c86d-xfpjn   1/1     Running             0          3s

# In second window, lets start a simple http server using sample
code
> kubectl create deployment httpenv --image=bretfisher/httpenv
deployment.apps/httpenv created

# Scale it to 5 replicas
> kubectl scale deployment/httpenv --replicas=5
deployment.apps/httpenv scaled

# Let's create a ClusterIP service (default)
> kubectl expose deployment/httpenv --port 8888
service/httpenv exposed

> kubectl get service
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
httpenv      ClusterIP   10.111.48.123   <none>        8888/TCP   51s
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP    69d
```
#### cURL the ClusterIP Service
- Remember this IP is cluster internal only.
- Create a Pod and connect to shell *in** the cluster
```
# --rm - when the pod stops, remove it
# --ot add shell into the pod 
# -- stop looking for options, only commands left
> kubectl run tmp-shell --rm -it --image bretfisher/netshoot -- bash
If you don't see a command prompt, try pressing enter.
tmp-shell:~#

tmp-shell:~# curl httpenv:8888
{"HOME":"/root","HOSTNAME":"httpenv-b9b9c86d-fjvxf","KUBERNETES_PORT":"tcp://10.96.0.1:443","KUBERNETES_PORT_443_TCP":"tcp://10.96.0.1:443","KUBERNETES_PORT_443_TCP_ADDR":"10.96.0.1","KUBERNETES_PORT_443_TCP_PORT":"443","KUBERNETES_PORT_443_TCP_PROTO":"tcp","KUBERNETES_SERVICE_HOST":"10.96.0.1","KUBERNETES_SERVICE_PORT":"443","KUBERNETES_SERVICE_PORT_HTTPS":"443","PATH":"/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"}tmp-shell:~#
```

### Running a shell in Kubernetes pods
Since version 1.18, the kubectl run command only creates a single pod, with a single container from a single image. Here's what --help says about the run command format:

```
kubectl run NAME --image=image [--env="key=value"] [--port=port] [--dry-run=server|client] [--overrides=inline-json] [--command] -- [COMMAND] [args...] [options]
```

Man, that's confusing, and it took me a while to understand all the parts of that:

1. `kubectl run NAME`: that's the easy part. The run command requires a name. It also requires an image to create the container from. Name and image are the only two required parts of a `run` command.

2. `--rm`: Like `docker run`, it will delete the pod after it exits.

3. `-it`: Like `docker run`, this is shorthand for two different options. They can exist together because the short version of each option only requires one dash, and like docker and many other Linux commands, single-letter options can be combined in a shorthand. `-i` is short for `--stdin=true` and keeps the input connection open between your shell and the container (so we can type multiple commands like curl without having to start a new container.) `-`t is short for `--tty=true` and allocates a virtual terminal for us to use in the container (which we run a bash shell in that tty).  We often use these two options together when we want a shell inside a container (via `run`, `exec`, etc.)

4. `--image`: The container image we want to start the container from. It's required in a `run` command.

5. `-- [COMMAND] [args...] [options]`: This is the tricky part. The double-dash is a common shell way for tools "to signify the end of command options, after which only positional arguments are accepted." In this case the double-dash separates the kubectl CLI options and allows us to overwrite the Dockerfile CMD with a new command and arguments/options.  Unlike docker run, kubectl run requires the double-dash to override the command. You can also just use `--command` rather than the double dash, but I tend to prefer the double-dash method because it's used in many other areas of Linux shells and it also doesn't require me to quote the whole command I want to override.

### Creating a NodePort and LoadBalancer Service
- [NodePort docs](https://kubernetes.io/docs/concepts/services-networking/service/#nodeport)

```
> kubectl get all
NAME                         READY   STATUS    RESTARTS   AGE
pod/httpenv-b9b9c86d-f25gn   1/1     Running   0          143m
pod/httpenv-b9b9c86d-fjvxf   1/1     Running   0          143m
pod/httpenv-b9b9c86d-kql8c   1/1     Running   0          143m
pod/httpenv-b9b9c86d-mkpfg   1/1     Running   0          143m
pod/httpenv-b9b9c86d-xfpjn   1/1     Running   0          145m
pod/tmp-shell                1/1     Running   0          121m

NAME                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/httpenv      ClusterIP   10.111.48.123   <none>        8888/TCP   133m
service/kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP    69d

NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/httpenv   5/5     5            5           145m

NAME                               DESIRED   CURRENT   READY   AGE
replicaset.apps/httpenv-b9b9c86d   5         5         5       145m

# Let's expose a NodePort so we can access it via the host IP
(including localhost on Windows/Linux/macOS)
> kubectl expose deployment/httpenv --port 8888 --name httpenv-np --type NodePort
service/httpenv-np exposed

> kubectl get services
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
httpenv      ClusterIP   10.111.48.123   <none>        8888/TCP         21h
httpenv-np   NodePort    10.104.233.6    <none>        8888:32726/TCP   42s
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP          69d
```

- NodePort service also creates a ClusterIP
- These three service types are additive, each one
creates the ones above it:
  - ClusterIP
  - NodePort
  - LoadBalancer
  
#### Add a LoadBalancer Service
- If you're on Docker Desktop, it provides a built-in LoadBalancer that publishes the --port on localhost

```
> kubectl expose deployment/httpenv --port 8888 --name httpenv-lb --type LoadBalancer
service/httpenv-lb exposed

> kubectl get services
NAME         TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
httpenv      ClusterIP      10.111.48.123   <none>        8888/TCP         22h
httpenv-lb   LoadBalancer   10.96.172.251   <pending>     8888:32198/TCP   5s
httpenv-np   NodePort       10.104.233.6    <none>        8888:32726/TCP   43m
kubernetes   ClusterIP      10.96.0.1       <none>        443/TCP          69d
> curl localhost:8888
```

- If you're on kubeadm, minikube, or microk8s
  - No built-in LB
  - You can still run the command, it'll just stay at "pending" (but its NodePort works)
  
```
# Let's remove the Services and Deployment
> kubectl delete service/httpenv service/httpenv-np
> kubectl delete service/httpenv-lb deployment/httpenv
```

### Kubernetes Services DNS
- [Kubernetes DNS Specification](https://github.com/kubernetes/dns/blob/master/docs/specification.md)
- [CoreDNS for Kubernetes](https://coredns.io/plugins/kubernetes/)
- Starting with 1.11, internal DNS is provided by CoreDNS
- Like Swarm, this is DNS-Based Service Discovery
- So far we've been using hostnames to access Services
`> curl <hostname>`
- But that only works for Services in the same Namespace
```
> kubectl get namespaces
NAME                   STATUS   AGE
default                Active   69d
kube-node-lease        Active   69d
kube-public            Active   69d
kube-system            Active   69d
kubernetes-dashboard   Active   69d
```
- Services also have a FQDN
`> curl <service>.<namespace>.svc.cluster.local`

## Kubernetes Management Techniques
- These commands use helper templates called "generators"
- Every resource in Kubernetes has a specification or "spec"
`>kubectl create deployment sample --image nginx --dry-run=client -o yaml`
- You can output those templates with `--dry-run=client -o yaml`
- You can use those YAML defaults as a starting point
- Generators are "opinionated defaults"
- 
### YAML Generators in kubectl Commands
- [Kubectl Usage Conventions](https://kubernetes.io/docs/reference/kubectl/conventions/)
```
> kubectl create deployment test --image nginx
deployment.apps/test created

# Using dry-run with yaml output we can see the generators
> kubectl create deployment test --image nginx --dry-run=client -o yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: test
  name: test
spec:
  replicas: 1
  selector:
    matchLabels:
      app: test
  strategy: {}
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: test
    spec:
      containers:
      - image: nginx
        name: nginx
        resources: {}
status: {}

> kubectl create job test --image nginx --dry-run=client -o yaml
apiVersion: batch/v1
kind: Job
metadata:
  creationTimestamp: null
  name: test
spec:
  template:
    metadata:
      creationTimestamp: null
    spec:
      containers:
      - image: nginx
        name: test
        resources: {}
      restartPolicy: Never
status: {}
>kubectl expose deployment/test --port 80
service/test exposed

> kubectl expose deployment/test --port 80 --dry-run=client -o yaml
apiVersion: v1
kind: Service
metadata:
  creationTimestamp: null
  labels:
    app: test
  name: test
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    app: test
status:
  loadBalancer: {}
  
# Cleanup
> kubectl delete deployment test
  
```
- You need the deployment to exist before this works

### Imperative vs Declarative
- Imperative: Focus on how a program operates
- Declarative: Focus on what a program should accomplish
- Example: "I'd like a cup of coffee"
- Imperative: I boil water, scoop out 42 grams of medium-fine
grounds, poor over 700 grams of water, etc.
- Declarative: "Barista, I'd like a a cup of coffee".
(Barista is the engine that works through the
steps, including retrying to make a cup, and is
only finished when I have a cup)

#### Kubernetes Imperative
- Examples: `kubectl run`, `kubectl create deployment`, `kubectl update`
  - We start with a state we know (no deployment exists)
  - We ask kubectl run to create a deployment
- Different commands are required to change that deployment
- Different commands are required per object
- Imperative is easier when you know the state
- Imperative is easier to get started
- Imperative is easier for humans at the CLI
- Imperative is NOT easy to automate

#### Kubernetes Declarative
- Example: `kubectl apply -f my-resources.yaml`
  - We don't know the current state
  - We only know what we want the end result to be (yaml contents)
- Same command each time (tiny exception for delete)
- Resources can be all in a file, or many files (apply a whole dir)
- Requires understanding the YAML keys and values
- More work than `kubectl run` for just starting a pod
- The easiest way to automate
- The eventual path to GitOps happiness

### Three Management Approaches
- [Kubernetes Object Management](https://kubernetes.io/docs/concepts/overview/working-with-objects/object-management/)
- [Managing Kubernetes Objects Using Imperative Commands](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/imperative-command/)
- [Imperative Management of Kubernetes Objects Using Configuration Files
](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/imperative-config/)
- [https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/)
- Imperative commands: run, expose, scale, edit, create deployment
  - Best for dev/learning/personal projects
  - Easy to learn, hardest to manage over time
- Imperative objects: create -f file.yml, replace -f file.yml, delete...
  - Good for prod of small environments, single file per command
  - Store your changes in git-based yaml files
  - Hard to automate
- Declarative objects: apply -f file.yml or dir\, diff
  - Best for prod, easier to automate
  - Harder to understand and predict changes
  
#### Three Management Approaches
- Most Important Rule:
  - Don't mix the three approaches
- Bret's recommendations:
  - Learn the Imperative CLI for easy control of local and test setups
  - Move to `apply -f file.yml` and `apply -f directory\` for prod
  - Store yaml in git, git commit each change before
you apply
- This trains you for later doing GitOps (where git
commits are automatically applied to clusters)

## Moving to Declarative Kubernetes YAML

### Using kubectl apply
- [Declarative Management of Kubernetes Objects Using Configuration Files](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/)
```
# create/update resources in a file
> kubectl apply -f myfile.yaml

# create/update a whole directory of yaml
> kubectl apply -f myyaml/

# create/update from a URL
> kubectl apply -f https://bret.run/pod.yml

# Be careful, lets look at it first (browser or curl)

> curl -L https://bret.run/pod
# Win PoSH? start https://bret.run/pod.yml
```
### Kubernetes Configuration YAML
- [Objects In Kubernetes](https://kubernetes.io/docs/concepts/overview/working-with-objects/)
- Kubernetes configuration file (YAML or JSON)
- Each file contains one or more manifests
- Each manifest describes an API object (deployment, job, secret)
- Each manifest needs four parts (root key:values in the file)
  - apiVersion:
  - kind:
  - metadata:
  - spec:
- pod.yaml
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.17.3
      ports:
        - containerPort: 80

```
- deployment.yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  selector:
    matchLabels:
      app: nginx
  replicas: 2
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.17.3
          ports:
            - containerPort: 80

```
- app.yml - combined a service and a deployment
```
apiVersion: v1
kind: Service
metadata:
  name: app-nginx-service
spec:
  type: NodePort
  ports:
    - port: 80
  selector:
    app: app-nginx
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: app-nginx
  template:
    metadata:
      labels:
        app: app-nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.17.3
          ports:
            - containerPort: 80

```

### Building Your YAML Files
- kind: We can get a list of resources the cluster supports
`> kubectl api-resources`
- Notice some resources have multiple API's (old vs. new)
- apiVersion: We can get the API versions the cluster supports
`> kubectl api-versions`
- metadata: only name is required
- spec: Where all the action is at!

```
> kubectl api-resources
NAME                                SHORTNAMES   APIVERSION                        NAMESPACED   KIND
bindings                                         v1                                true         Binding
componentstatuses                   cs           v1                                false        ComponentStatus
configmaps                          cm           v1                                true         ConfigMap
endpoints                           ep           v1                                true         Endpoints
events                              ev           v1                                true         Event


> kubectl api-versions
admissionregistration.k8s.io/v1
apiextensions.k8s.io/v1
apiregistration.k8s.io/v1
apps/v1
authentication.k8s.io/v1
authorization.k8s.io/v1
autoscaling/v1
autoscaling/v2
batch/v1
```

- kind + api-versions are used together to decide wich resource you will get and which api-version will be used for the resource

### Building Your YAML spec
- [Kubernetes API Reference](https://kubernetes.io/docs/reference/#api-reference)
- We can get all the keys each kind supports
`> kubectl explain services --recursive`
`> kubectl explain services.spec`
- We can walk through the spec this way
`> kubectl explain services.spec.type`
- spec: can have sub spec: of other resources
`> kubectl explain
deployment.spec.template.spec.volumes.nfs.server`
- We can also use docs
  - kubernetes.io/docs/reference/#api-reference
  
```
> kubectl explain services --recursive
KIND:       Service
VERSION:    v1

DESCRIPTION:
    Service is a named abstraction of software service (for example, mysql)
    consisting of local port (for example 3306) that the proxy listens on, and
    the selector that determines which pods will answer requests sent through
    the proxy.

FIELDS:
  apiVersion    <string>
  kind  <string>
  metadata      <ObjectMeta>
    annotations <map[string]string>
    
    
> kubectl explain services.spec.type

KIND:       Service
VERSION:    v1

FIELD: type <string>
ENUM:
    ClusterIP
    ExternalName
    LoadBalancer
    NodePort

DESCRIPTION:
    type determines how the Service is exposed. Defaults to ClusterIP. Valid
    options are ExternalName, ClusterIP, NodePort, and LoadBalancer. "ClusterIP"
    allocates a cluster-internal IP address for load-balancing to endpoints.
    Endpoints are determined by the selector or if that is not specified, by
    manual construction of an Endpoints object or EndpointSlice objects. If    


> kubectl explain deployment.spec.template.spec.volumes.nfs.server
GROUP:      apps
KIND:       Deployment
VERSION:    v1

FIELD: server <string>


DESCRIPTION:
    server is the hostname or IP address of the NFS server. More info:
    https://kubernetes.io/docs/concepts/storage/volumes#nfs
```

### Dry Run CLI Changes
The dry run feature was tweaked since Kubernetes 1.18 and the option name has changed slightly, but its purpose and functionality has not, so I didn't think it was necessary to re-record the whole video. You'll learn about how you can use dry run to test your changes before they are applied to a cluster.  The `--dry-run` option is no longer just a true/false option has as expanded to accept multiple values.

The option `--dry-run` has changed to be `--dry-run=client`.

`--server-dry-run` is changed to `--dry-run=server`.

The two options were changed to be more consistent.  If you try to use the old options in a command, you'll get a warning to use the new format.

### Dry Runs and Diff's
- [APIServer dry-run and kubectl diff](https://kubernetes.io/blog/2019/01/14/apiserver-dry-run-and-kubectl-diff/)
- New stuff, not out of beta yet (1.15) dry-run a create (client side only)
`> kubectl apply -f app.yml --dry-run`
- dry-run a create/update on server
`> kubectl apply -f app.yml --server-dry-run`
- see a diff visually
`> kubectl diff -f app.yml`

```
> kubectl apply -f app.yml --dry-run=server
service/app-nginx-service created (server dry run)
deployment.apps/app-nginx-deployment created (server dry run)

> kubectl diff -f app.yml
```

### Labels and Label Selectors
- [Label selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/#label-selectors)
- [Labels and Annotations in Kubernetes](https://vsupalov.com/kubernetes-labels-annotations-difference/)
- [Recommended Labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/)
- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)

- Labels goes under metadata: in your YAML
- Simple list of key: value for identifying your resource later by
selecting, grouping, or filtering for it
- Common examples include tier: frontend, app: api, env: prod,
customer: acme.co
- Not meant to hold complex, large, or nonidentifying info, which is what annotations are for
- filter a get command
`> kubectl get pods -l app=nginx`
- apply only matching labels
`> kubectl apply -f myfile.yaml -l app=nginx`

#### Label Selectors
- The "glue" telling Services and Deployments which pods are theirs
- Many resources use Label Selectors to "link" resource dependencies
- You'll see these match up in the Service and Deployment YAML
- Use Labels and Selectors to control which pods go to which nodes
- Taints and Tolerations also control node placement

## Next steps and the future of Kubernetes
- Storage and stateful workloads are harder in all systems
- Containers make it both harder and easier than before
- StatefulSets is a new resource type, making Pods more sticky
- Avoid stateful workloads for first few
deployments until you're good at the basics
- Use db-as-a-service whenever you can
### Storage in Kubernetes
- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
-  Creating and connecting Volumes: 2 types
- Volumes
  - Tied to lifecycle of a Pod
  - All containers in a single Pod can share them
- PersistentVolumes
  - Created at the cluster level, outlives a Pod
  - Separates storage config from Pod using it
  - Multiple Pods can share them
- CSI plugins are the new way to connect to storage

### Ingress
- [Set up Ingress on Minikube with the NGINX Ingress Controller](https://v1-33.docs.kubernetes.io/docs/tasks/access-application-cluster/ingress-minikube/)
- [Traefik & Kubernetes](https://doc.traefik.io/traefik/v2.0/providers/kubernetes-crd/#traefik-ingressroute-definition)
- [Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- None of our Service types work at OSI Layer 7 (HTTP)
- How do we route outside connections based on hostname or URL?
- Ingress Controllers (optional) do this with 3rd party proxies
- Nginx is popular, but Traefik, HAProxy, F5, Envoy, Istio, etc.
- Note this is still beta (in 1.15) and becoming popular
- Implementation is specific to Controller chosen

### CRD's and The Operator Pattern
- [Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [Operatorhub](https://operatorhub.io/)
- [awesome-operators - Git](https://github.com/operator-framework/awesome-operators)
- You can add 3rd party Resources and Controllers
- This extends Kubernetes API and CLI
- A pattern is starting to emerge of using these together
- Operator: automate deployment and management of complex apps
- e.g. Databases, monitoring tools, backups, and custom ingresses

### Higher Deployment Abstractions
- [docker.compose-on-kubernetes](https://github.com/docker-archive-public/docker.compose-on-kubernetes/tree/master/docs)
- [Introducing kustomize](https://kubernetes.io/blog/2018/05/29/introducing-kustomize-template-free-configuration-customization-for-kubernetes/)
- [kustomize - Git](https://github.com/kubernetes-sigs/kustomize)
- [docker.app - Git](https://github.com/docker-archive-public/docker.app)
- [Cloud Native Application Bundle](https://cnab.io/)
- All our kubectl commands just talk to the Kubernetes API
- Kubernetes has limited built-in templating, versioning, tracking,
and management of your apps
- There are now over 60 3rd party tools to do that, but many are
defunct
- Helm is the most popular
- "Compose on Kubernetes" comes with Docker
Desktop
- Remember these are optional, and your distro
may have a preference
- Most distros support Helm

#### Templating YAML
- Many of the deployment tools have templating options
- You'll need a solution as the number of environments/apps grow
- Helm was the first "winner" in this space, but can be complex
- Official Kustomize feature works out-of-the-box (as of 1.14)
- `docker app` and compose-on-kubernetes are Docker's way

### Kubernetes Dashboard
- [dashboard - Git](https://github.com/kubernetes-retired/dashboard)
- Default GUI for "upstream" Kubernetes **github.com/kubernetes/dashboard**
- Some distributions have their own GUI (Rancher, Docker Ent,
OpenShift)
- Clouds don't have it by default
- Let's you view resources and upload YAML

### Kubectl Namespaces and Context
- [Configure Access to Multiple Clusters](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)
- [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- Namespaces limit scope, aka "virtual clusters"
- Not related to Docker/Linux namespaces
- Won't need them in small clusters
- There are some built-in, to hide system stuff from kubectl "users"
```
> kubectl get namespaces
> kubectl get all --all-namespaces
```
- Context changes kubectl cluster and namespace
- See `~/.kube/config file`
```
> kubectl config get-contexts
> kubectl config set*
```

```
> kubectl get namespaces
NAME                   STATUS   AGE
default                Active   72d
kube-node-lease        Active   72d
kube-public            Active   72d
kube-system            Active   72d

> kubectl get all --all-namespaces
NAMESPACE              NAME                                             READY   STATUS    RESTARTS      AGE
kube-system            pod/coredns-559f6c778d-t5dkk                     1/1     Running   14 (8h ago)   72d
kube-system            pod/etcd-minikube                                1/1     Running   14 (8h ago)   72d
kube-system            pod/kindnet-d8hgt                                1/1     Running   14 (8h ago)   72d
kube-system            pod/kube-apiserver-minikube                      1/1     Running   14 (8h ago)   72d
kube-system            pod/kube-controller-manager-minikube             1/1     Running   14 (8h ago)   72d
kube-system            pod/kube-proxy-92kjh                             1/1     Running   14 (8h ago)   72d
kube-system            pod/kube-scheduler-minikube                      1/1     Running   14 (8h ago)   72d
kube-system            pod/storage-provisioner                          1/1     Running   28 (8h ago)   72d
kubernetes-dashboard   pod/dashboard-metrics-scraper-69cbd87b98-flvq6   1/1     Running   12 (8h ago)   71d
kubernetes-dashboard   pod/kubernetes-dashboard-6df74558bd-zlrfb        1/1     Running   24 (8h ago)   71d

NAMESPACE              NAME                                TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                  AGE
default                service/kubernetes                  ClusterIP   10.96.0.1        <none>        443/TCP                  72d
kube-system            service/kube-dns                    ClusterIP   10.96.0.10       <none>        53/UDP,53/TCP,9153/TCP   72d
kubernetes-dashboard   service/dashboard-metrics-scraper   ClusterIP   10.100.185.72    <none>        8000/TCP                 71d
kubernetes-dashboard   service/kubernetes-dashboard        ClusterIP   10.104.205.245   <none>        80/TCP                   71d

NAMESPACE     NAME                        DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
kube-system   daemonset.apps/kindnet      1         1         1       1            1           <none>                   72d
kube-system   daemonset.apps/kube-proxy   1         1         1       1            1           kubernetes.io/os=linux   72d

NAMESPACE              NAME                                        READY   UP-TO-DATE   AVAILABLE   AGE
kube-system            deployment.apps/coredns                     1/1     1            1           72d
kubernetes-dashboard   deployment.apps/dashboard-metrics-scraper   1/1     1            1           71d
kubernetes-dashboard   deployment.apps/kubernetes-dashboard        1/1     1            1           71d

NAMESPACE              NAME                                                   DESIRED   CURRENT   READY   AGE
kube-system            replicaset.apps/coredns-559f6c778d                     1         1         1       72d
kubernetes-dashboard   replicaset.apps/dashboard-metrics-scraper-69cbd87b98   1         1         1       71d
kubernetes-dashboard   replicaset.apps/kubernetes-dashboard-6df74558bd        1         1         1       71d

> kubectl config get-contexts
CURRENT   NAME       CLUSTER    AUTHINFO   NAMESPACE
*         minikube   minikube   minikube   default
```

### Future of Kubernetes
- [Release Note](https://kubernetes.io/releases/notes/)
- More focus on stability and security
  - 1.14, 1.15, largely dull releases (a good thing!)
  - Recent security audit has created backlog
- Clearing away deprecated features like kubectl run generators
- Improving features like server-side dry-run
- More and improved Operators
- Helm 3.0 (easier deployment, chart repos, libs)
- More declarative-style features
- Better Windows Server support
- More edge cases, kubeadm HA clusters

#### Related Projects
- Kubernetes has become the "differencing and scheduling engine
backbone" for so many new projects
- Knative - Serverless workloads on Kubernetes
- k3s - mini, simple Kubernetes
- k3OS - Minimal Linux OS for k3s
- Service Mesh - New layer in distributed app traffic
for better control, security, and monitoring