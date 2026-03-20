# Docker & Podman Commands Cheatsheet

**LPI 701-200 DevOps Tools Engineer — Objective 702**

---

## Docker vs Podman Quick Comparison

| Feature | Docker | Podman |
|---------|--------|--------|
| Daemon | `dockerd` required | Daemonless |
| Root required | Yes (default) | No (rootless native) |
| Socket | `/var/run/docker.sock` | `/run/user/UID/podman/podman.sock` |
| Compose | `docker compose` | `podman-compose` |
| Pods | Via K8s only | Native pod support |
| CLI compat | `docker` | `podman` (drop-in replacement) |

```bash
# Use podman as docker drop-in replacement
alias docker=podman
```

---

## Container Lifecycle

```bash
# Run
docker run nginx                               # Foreground
docker run -d nginx                            # Detached
docker run -d --name web nginx                 # Named
docker run -d -p 8080:80 nginx                 # Port mapping
docker run -d -p 127.0.0.1:8080:80 nginx       # Bind to localhost only
docker run -it ubuntu bash                     # Interactive
docker run --rm ubuntu echo hello              # Auto-remove on exit
docker run -e VAR=value nginx                  # Environment var
docker run --env-file .env nginx               # Env file
docker run --restart always nginx              # Always restart

# List
docker ps                    # Running containers
docker ps -a                 # All containers
docker ps -q                 # IDs only
docker ps -aq                # All container IDs

# Stop / Start
docker stop web              # Graceful stop (SIGTERM, then SIGKILL after 10s)
docker stop -t 30 web        # Custom timeout
docker start web
docker restart web
docker kill web              # Immediate kill (SIGKILL)
docker kill -s SIGUSR1 web   # Send specific signal
docker pause web
docker unpause web

# Remove
docker rm web                # Remove stopped container
docker rm -f web             # Force remove running container
docker rm $(docker ps -aq)   # Remove all stopped containers
docker container prune       # Remove all stopped containers
```

---

## Container Inspection & Debugging

```bash
docker logs web
docker logs -f web                    # Follow (tail -f)
docker logs --tail 100 web            # Last 100 lines
docker logs --since 1h web            # Last 1 hour

docker exec -it web bash              # Interactive shell
docker exec web ls /etc               # One-off command
docker exec -u root web bash          # As root user

docker inspect web                    # Full JSON metadata
docker inspect web --format '{{.State.Status}}'
docker inspect web --format '{{.NetworkSettings.IPAddress}}'

docker top web                        # Running processes
docker stats                          # Live resource usage
docker stats --no-stream              # One-shot stats
docker stats web db                   # Specific containers

docker port web                       # Port mappings
docker diff web                       # Changed files since container start

docker cp web:/etc/nginx/nginx.conf . # Copy from container
docker cp ./nginx.conf web:/etc/nginx/ # Copy to container
```

---

## Image Management

```bash
docker images                         # List images
docker images -a                      # Include intermediate layers
docker images -q                      # IDs only

docker pull nginx                     # Pull latest
docker pull nginx:1.25                # Pull specific tag
docker pull nginx@sha256:abc...       # Pull by digest

docker push myrepo/myapp:v1.0         # Push to registry
docker push --all-tags myrepo/myapp   # Push all tags

docker tag nginx:1.25 myrepo/nginx:1.25  # Tag image
docker tag myapp:latest myapp:v1.0

docker rmi nginx:1.25                 # Remove image
docker rmi -f nginx:1.25              # Force remove
docker image prune                    # Remove dangling images
docker image prune -a                 # Remove ALL unused images

docker history nginx                  # Show image layers
docker inspect nginx:latest           # Image metadata

docker save nginx > nginx.tar         # Export to tar
docker save nginx | gzip > nginx.tar.gz
docker load < nginx.tar               # Import tar
docker load -i nginx.tar.gz

docker export web > web.tar           # Export container filesystem
docker import web.tar myimage:tag     # Import as image
```

---

## Registry Login

```bash
docker login                          # Docker Hub (interactive)
docker login -u user -p token ghcr.io # GitHub Container Registry
docker login registry.example.com     # Private registry
docker logout

# Credentials stored in:
cat ~/.docker/config.json
```

---

## Networking

```bash
# List networks
docker network ls

# Create
docker network create mynet
docker network create --driver bridge mynet
docker network create --subnet 172.20.0.0/16 --gateway 172.20.0.1 mynet
docker network create --driver overlay mynet    # Swarm overlay
docker network create --internal mynet          # No external access

# Connect containers
docker run -d --name c1 --network mynet nginx
docker run -d --name c2 --network mynet nginx
# c1 and c2 can reach each other by name!

docker network connect mynet web       # Connect running container
docker network disconnect mynet web    # Disconnect

# Inspect
docker network inspect mynet
docker network inspect mynet --format '{{.IPAM.Config}}'

# Remove
docker network rm mynet
docker network prune                   # Remove unused networks

# Host network (container uses host network stack)
docker run --network host nginx

# No network
docker run --network none nginx
```

---

## Storage (Volumes & Bind Mounts)

```bash
# Named volumes
docker volume create mydata
docker volume ls
docker volume inspect mydata
docker volume rm mydata
docker volume prune                    # Remove unused volumes

# Run with named volume
docker run -d -v mydata:/var/lib/postgresql/data postgres
docker run -d --mount type=volume,source=mydata,target=/data nginx

# Bind mounts
docker run -d -v $(pwd)/html:/usr/share/nginx/html nginx
docker run -d -v $(pwd)/config:/etc/nginx/conf.d:ro nginx   # Read-only
docker run -d --mount type=bind,source=$(pwd),target=/app node

# tmpfs (memory; data lost on stop)
docker run --tmpfs /tmp nginx
docker run --mount type=tmpfs,target=/tmp nginx
```

---

## Build

```bash
docker build -t myapp:latest .                    # Basic build
docker build -f Dockerfile.prod -t myapp:prod .   # Custom Dockerfile
docker build --build-arg VERSION=2.0 -t myapp .   # Build arg
docker build --no-cache -t myapp .                # No cache
docker build --target builder -t myapp .          # Specific stage

# BuildKit (default Docker >= 23)
DOCKER_BUILDKIT=1 docker build -t myapp .
docker buildx build -t myapp:latest .

# Multi-platform
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t myrepo/myapp:latest \
  --push .
```

---

## Docker Compose Commands

```bash
# Start
docker compose up                      # Foreground
docker compose up -d                   # Detached
docker compose up -d --build           # Build + start
docker compose up -d --force-recreate  # Force recreate containers

# Stop
docker compose stop                    # Stop, keep containers
docker compose down                    # Stop + remove containers
docker compose down -v                 # + remove volumes
docker compose down --rmi all -v       # + remove images + volumes

# View
docker compose ps                      # Service status
docker compose logs                    # All logs
docker compose logs -f                 # Follow
docker compose logs -f web             # Specific service
docker compose top                     # Processes

# Execute
docker compose exec web bash           # Shell into service
docker compose exec db psql -U postgres
docker compose run --rm web pytest     # One-off container

# Build
docker compose build                   # Build images
docker compose pull                    # Pull images

# Scale
docker compose up -d --scale web=3

# Update
docker compose pull web                # Pull new image
docker compose up -d web               # Recreate with new image

# Config
docker compose config                  # Show merged config
```

---

## Dockerfile Quick Reference

```dockerfile
FROM ubuntu:22.04               # Base image
FROM node:20-alpine AS builder  # Named build stage

ARG VERSION=1.0                 # Build-time variable
ENV NODE_ENV=production         # Runtime environment variable
LABEL maintainer="me@example.com"

WORKDIR /app                    # Set working directory

COPY package*.json ./           # Copy specific files
COPY . .                        # Copy all (respects .dockerignore)
COPY --chown=node:node . .      # With ownership
COPY --from=builder /app/dist . # From another build stage

ADD archive.tar.gz /app/        # COPY + auto-extract tarballs

RUN apt-get update && apt-get install -y \
    curl \
    && rm -rf /var/lib/apt/lists/*  # Clean in same layer!

EXPOSE 80                       # Document port
EXPOSE 80/tcp 53/udp

USER node                       # Set user
USER 1000:1000

VOLUME /data                    # Mount point

HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
  CMD curl -f http://localhost/ || exit 1

# CMD — default command (can be overridden)
CMD ["nginx", "-g", "daemon off;"]    # Exec form (preferred)
CMD nginx                             # Shell form (/bin/sh -c)

# ENTRYPOINT — main executable
ENTRYPOINT ["python", "app.py"]       # Exec form
```

**CMD vs ENTRYPOINT:**
```
ENTRYPOINT ["python"]   CMD ["app.py"]
→ docker run myimg              runs: python app.py
→ docker run myimg debug.py     runs: python debug.py
→ docker run --entrypoint sh myimg  overrides ENTRYPOINT
```

---

## .dockerignore

```
.git
node_modules
*.log
.env*
dist
__pycache__
*.pyc
.DS_Store
Dockerfile
docker-compose*.yml
```

---

## Podman-Specific Commands

```bash
# Rootless (no sudo)
podman run --rm -it fedora bash
podman run -d --name web -p 8080:80 nginx

# Pods (like K8s pods — shared network namespace)
podman pod create --name mypod -p 8080:80
podman run -d --pod mypod nginx
podman run -d --pod mypod --name app myapp
podman pod ps                          # List pods
podman pod start/stop/rm mypod

# Generate K8s YAML from running pod
podman generate kube mypod > pod.yaml

# Play K8s YAML
podman play kube pod.yaml

# Socket (for rootless)
export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/podman/podman.sock

# Install on Kali
sudo apt install podman
```

---

## Image Security Scanning

```bash
# Trivy
sudo apt install trivy
trivy image nginx:latest
trivy image --severity HIGH,CRITICAL myapp:latest
trivy fs /path/to/project
trivy repo https://github.com/org/repo

# Docker Scout
docker scout cves nginx:latest
docker scout recommendations nginx:latest

# Syft (SBOM generation)
syft nginx:latest -o spdx-json > sbom.json

# Grype (scan SBOM or image)
grype nginx:latest
grype sbom:./sbom.json
```

---

## Resource Limits

```bash
docker run --memory 512m nginx              # Memory limit
docker run --memory 512m --memory-swap 1g nginx  # Swap
docker run --cpus 1.5 nginx                # 1.5 CPU cores
docker run --cpu-shares 512 nginx          # Relative CPU weight
docker run --pids-limit 100 nginx          # Max PIDs
docker run --ulimit nofile=1024:1024 nginx # File descriptor limit
```

---

## Security Options

```bash
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE nginx
docker run --read-only --tmpfs /tmp nginx
docker run --user 1000:1000 nginx
docker run --security-opt no-new-privileges nginx
docker run --security-opt seccomp=profile.json nginx
docker run --security-opt apparmor=docker-default nginx
docker run --pid host nginx                # Share host PID namespace
docker run --privileged nginx              # Full host access (AVOID!)
```
