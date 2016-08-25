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