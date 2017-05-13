Install Docker (instructions for linux):
https://docs.docker.com/linux/started

Build Docker image (in golem source root).
```
docker build -t gnr .
```

Run GNR container.
```
docker run gnr
```

Dy default the container's IP address is 172.17.0.X starting from 172.17.0.1.
To check IP addresses type
```
docker network inspect bridge
```

# General concept

A container is a root file system, standard unit in which an application resides. Each container has its own processes, memory, devices and network stack. Containers are managed by Docker engine. 
Containers leverage shared resources and do not require a hypervisor or full OS. 
A Docker image is a snaphsot of an application and is a basis of a container. The Docker engine instantiates a new process based on the image and adds a read/write layer to the top of the image to create a container. 


# Resource management
Docker is using cgroups (kernel feature that limits and isolates resource  usage) to group processes running in container. 

For CPU we can use:

* `-cpuset` switch for `run` command. It pin container process to specific set of cpus.Processes will be executed only on speicified cores (eg. `--cpuset=0,1` will be executed only on first two cores).
* We cannot user `-c` option, its only relative weight for containers, it's not related to CPU speed or non-relative usage. 

For memory we can use:
* `-m` switch for `run` command. It allows to define limits for memory usage. It can be defined in bytes or with suffic (k, m, g). We should take into account that docker will receive twice as much memory as was defined (for swap).

For disk usage:
* We can't limit disk usage, but we can define default value for new containers by running command:

` docker -d --storage-opt dm.basesize=5G`

Default docker size is 10GB.

# Security

## Gosu and privilages
In golem images 1.1 this tool was used: https://github.com/tianon/gosu to run application as proper user with right privilages. 

## AppArmor
AppArmor is Linux kernel security module that restrict program capabilites per program. It's used by Docker containers to increase security. 

# Useful links

* [Docker SDK for Python](https://github.com/docker/docker-py)

# Alternatives

## RKT from CoreOs
https://github.com/coreos/rkt CLI for running app containers on Linux

# Useful information
* It's important to use exact software version in repo, otherwise containers from the same Dockerfile may be different (they may download different software version). 
* Metadata to Dockers can be added with command `--label`
* Be careful with `latest` tag. It just mean that that was the latest created version of Docker image, not the newest. 
* [Lightweight docker images in 5 steps](https://semaphoreci.com/blog/2016/12/13/lightweight-docker-images-in-5-steps.html)