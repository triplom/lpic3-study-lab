# Topic 352 — Container Virtualization

## Overview

This is the highest-weight topic on exam 305. It covers Linux namespaces and cgroups concepts, LXC containers, and Docker (the most heavily tested area).

---

## 352.1 — Linux Namespaces & cgroups (Concepts)

### Linux Namespaces

Namespaces isolate system resources so each container has its own view:

| Namespace | Isolates | Since Kernel |
|-----------|---------|-------------|
| PID | Process IDs (each container has PID 1) | 3.8 |
| NET | Network interfaces, routing tables, firewall rules | 3.0 |
| MNT | Filesystem mount points | 3.8 |
| UTS | Hostname and domain name | 3.0 |
| IPC | System V IPC, POSIX message queues | 3.0 |
| USER | User and group IDs (UID/GID mapping) | 3.8 |
| CGROUP | cgroup root directory | 4.6 |
| TIME | System clocks (per-container time) | 5.6 |

```bash
# View namespaces of a process
ls -la /proc/1/ns/
ls -la /proc/$$/ns/

# View namespaces of a Docker container
CONTAINER_PID=$(docker inspect -f '{{.State.Pid}}' mycontainer)
ls -la /proc/$CONTAINER_PID/ns/

# Enter a namespace (run command in another process's namespace)
nsenter --target $CONTAINER_PID --mount --pid --net -- /bin/bash

# Create a new network namespace
ip netns add myns
ip netns exec myns ip link list
ip netns delete myns

# unshare — launch process in new namespace(s)
unshare --pid --fork --mount-proc /bin/bash
```

### cgroups (Control Groups)

cgroups limit, prioritize, and account for resource usage.

```bash
# Check cgroup version
mount | grep cgroup
cat /proc/cgroups

# cgroups v2 — unified hierarchy
ls /sys/fs/cgroup/
cat /sys/fs/cgroup/cgroup.controllers   # Available controllers

# Create a cgroup and set limits
mkdir /sys/fs/cgroup/mygroup
echo "max 1073741824" > /sys/fs/cgroup/mygroup/memory.max   # 1 GiB
echo "200000 1000000" > /sys/fs/cgroup/mygroup/cpu.max      # 20% of 1 CPU

# Add a process to a cgroup
echo $$ > /sys/fs/cgroup/mygroup/cgroup.procs

# Systemd integration
systemctl set-property myservice.service CPUQuota=50%
systemctl set-property myservice.service MemoryMax=512M
systemd-cgls
systemd-cgtop
```

---

## 352.2 — LXC (Linux Containers)

LXC provides OS-level virtualization using namespaces and cgroups, offering a full Linux system per container.

### Installation & Setup

```bash
apt install lxc lxc-utils

# Check LXC installation
lxc-checkconfig    # Verify kernel support
```

### Container Lifecycle

```bash
# List templates
ls /usr/share/lxc/templates/

# Create container (download from internet)
lxc-create -n mycontainer -t download -- -d ubuntu -r focal -a amd64

# Create from local template
lxc-create -n mycontainer -t ubuntu

# Start container
lxc-start -n mycontainer
lxc-start -n mycontainer -F      # Foreground (attached to console)

# Stop container
lxc-stop -n mycontainer
lxc-stop -n mycontainer -k       # Kill (force)

# List containers
lxc-ls
lxc-ls --fancy                   # Detailed list with state, IP

# Container info
lxc-info -n mycontainer

# Attach to running container
lxc-attach -n mycontainer        # Open shell
lxc-attach -n mycontainer -- /usr/bin/env   # Run specific command

# Delete container (must be stopped)
lxc-destroy -n mycontainer
```

### LXC Configuration

```bash
# Container config file
/var/lib/lxc/<name>/config

# Key configuration options
lxc.rootfs.path = dir:/var/lib/lxc/<name>/rootfs
lxc.uts.name = mycontainer              # Hostname
lxc.net.0.type = veth                   # Network type
lxc.net.0.link = lxcbr0                # Bridge
lxc.net.0.flags = up
lxc.net.0.ipv4.address = 10.0.3.50/24  # Static IP
lxc.cgroup2.memory.max = 536870912     # 512 MB memory limit
lxc.cgroup2.cpu.max = 50000 100000     # 50% CPU limit

# Clone a container
lxc-copy -n source -N destination

# Snapshot (requires overlayfs backing)
lxc-snapshot -n mycontainer              # Create snapshot
lxc-snapshot -n mycontainer -L          # List snapshots
lxc-snapshot -n mycontainer -r snap0    # Restore snapshot
```

---

## 352.3 — Docker

### Architecture

```
docker CLI  ──→  Docker daemon (dockerd)  ──→  containerd  ──→  runc
                        │
                 /var/lib/docker/
                 /var/run/docker.sock    ← Unix socket (API)
```

### Images

```bash
# Pull from registry
docker pull ubuntu:22.04
docker pull nginx:latest
docker pull alpine

# List images
docker images
docker image ls

# Inspect image
docker image inspect nginx

# Build from Dockerfile
docker build -t myapp:1.0 .
docker build -t myapp:1.0 -f Dockerfile.prod .

# Tag image
docker tag myapp:1.0 myapp:latest
docker tag myapp:1.0 registry.example.com/myapp:1.0

# Push to registry
docker push registry.example.com/myapp:1.0

# Remove image
docker rmi myapp:1.0
docker image prune               # Remove dangling images
docker image prune -a            # Remove all unused images

# Save/load images
docker save -o myapp.tar myapp:1.0
docker load -i myapp.tar
```

### Containers

```bash
# Run container
docker run nginx                           # Foreground, attached
docker run -d nginx                        # Detached (background)
docker run -it ubuntu:22.04 /bin/bash      # Interactive with TTY
docker run --name mycontainer -d nginx     # Named container
docker run -p 8080:80 -d nginx             # Port mapping host:container
docker run -v /host/path:/container/path nginx  # Volume mount
docker run --rm ubuntu:22.04 echo "hello"  # Auto-remove on exit

# List containers
docker ps                    # Running
docker ps -a                 # All (including stopped)

# Start/stop/restart
docker start mycontainer
docker stop mycontainer      # Graceful (SIGTERM then SIGKILL after timeout)
docker kill mycontainer      # Immediate (SIGKILL)
docker restart mycontainer

# Interact with running container
docker exec -it mycontainer /bin/bash
docker exec mycontainer cat /etc/hostname

# Logs
docker logs mycontainer
docker logs -f mycontainer          # Follow (stream)
docker logs --tail 50 mycontainer

# Inspect
docker inspect mycontainer

# Stats
docker stats
docker stats mycontainer

# Copy files
docker cp mycontainer:/etc/nginx/nginx.conf ./nginx.conf
docker cp ./nginx.conf mycontainer:/etc/nginx/nginx.conf

# Remove containers
docker rm mycontainer              # Must be stopped
docker rm -f mycontainer           # Force remove running container
docker container prune             # Remove all stopped containers
```

### Dockerfile

```dockerfile
# Base image
FROM ubuntu:22.04

# Metadata
LABEL maintainer="admin@example.com"
LABEL version="1.0"

# Environment variables
ENV APP_HOME=/app
ENV PORT=8080

# Working directory
WORKDIR /app

# Copy files (COPY preferred over ADD for local files)
COPY requirements.txt .
COPY . .

# Run commands during build
RUN apt-get update && apt-get install -y \
    python3 \
    python3-pip \
    && rm -rf /var/lib/apt/lists/*

RUN pip3 install -r requirements.txt

# Create user (security best practice — don't run as root)
RUN useradd -m appuser
USER appuser

# Expose port (documentation only; doesn't actually publish)
EXPOSE 8080

# Volume mount point
VOLUME ["/data"]

# Startup command
# CMD — default command (can be overridden at runtime)
CMD ["python3", "app.py"]

# ENTRYPOINT — main process (CMD becomes default args)
ENTRYPOINT ["python3"]
CMD ["app.py"]
```

**ENTRYPOINT vs CMD:**
- `CMD` alone: entire command; overridable at `docker run`
- `ENTRYPOINT` alone: locked-in executable
- Both together: ENTRYPOINT is the executable, CMD provides default arguments (CMD overridable)

### Networking

```bash
# List networks
docker network ls

# Network drivers
# bridge   — default; isolated network per host
# host     — container shares host network stack
# none     — no networking
# overlay  — multi-host (Swarm/Kubernetes)
# macvlan  — container gets its own MAC/IP on host network

# Create network
docker network create mynet
docker network create --driver bridge --subnet 172.20.0.0/16 mynet

# Connect container to network
docker network connect mynet mycontainer
docker run --network mynet -d nginx

# Inspect network
docker network inspect bridge

# Remove network
docker network rm mynet
docker network prune
```

### Volumes & Storage

```bash
# Named volumes (managed by Docker)
docker volume create mydata
docker volume ls
docker volume inspect mydata
docker run -v mydata:/app/data nginx
docker volume rm mydata
docker volume prune

# Bind mounts (host path)
docker run -v /host/path:/container/path nginx
docker run --mount type=bind,source=/host/path,target=/container/path nginx

# tmpfs (in-memory; not persisted)
docker run --mount type=tmpfs,destination=/tmp nginx

# Volume drivers (plugins for external storage)
docker volume create --driver rexray/s3fs mybucket
```

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html
    networks:
      - frontend
    depends_on:
      - db

  db:
    image: postgres:14
    environment:
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: myapp
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - backend

networks:
  frontend:
  backend:

volumes:
  pgdata:
```

```bash
# Compose commands
docker compose up -d          # Start all services (detached)
docker compose down           # Stop and remove containers
docker compose down -v        # Also remove volumes
docker compose ps             # List services
docker compose logs -f        # Follow logs
docker compose exec web bash  # Shell into service
docker compose build          # Build images
docker compose pull           # Pull latest images
```

### Docker Security

```bash
# Run with limited capabilities
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE nginx

# Read-only filesystem
docker run --read-only nginx

# Limit resources
docker run --memory 512m --cpus 0.5 nginx

# Security options
docker run --security-opt no-new-privileges nginx
docker run --security-opt apparmor=myprofile nginx
docker run --security-opt seccomp=seccomp.json nginx

# Run as non-root user
docker run --user 1000:1000 nginx
```

---

## Practice Questions

1. Which Linux namespace isolates hostname from the host system?
   > UTS (Unix Time Sharing) namespace

2. What does `docker run --rm` do?
   > Automatically removes the container when it exits

3. What is the difference between `COPY` and `ADD` in a Dockerfile?
   > `ADD` can also extract tarballs and download URLs; `COPY` only copies local files — `COPY` is preferred for simplicity and clarity

4. A container is started with `docker run -v mydata:/app/data`. Where is the data stored on the host?
   > `/var/lib/docker/volumes/mydata/_data`

5. Which Docker network driver allows containers on different Docker hosts to communicate?
   > `overlay` network driver (used with Docker Swarm or Kubernetes)

6. What cgroups v2 file limits the maximum memory a cgroup can use?
   > `memory.max`
