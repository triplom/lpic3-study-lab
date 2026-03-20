# Topic 702: Application Container

**Weight: 13 | Exam: 701-200 (LPI DevOps Tools Engineer)**

---

## Table of Contents

- [702.1 Container Management (Weight: 5)](#7021-container-management)
- [702.2 Container Orchestration with Docker Compose (Weight: 3)](#7022-container-orchestration-with-docker-compose)
- [702.3 Container Image Building (Weight: 5)](#7023-container-image-building)

---

## 702.1 Container Management

**Weight: 5**

### Key Knowledge Areas
- Understand container fundamentals and OCI standards
- Manage containers with Docker and Podman
- Understand container networking and storage
- Understand container security concepts including rootless containers

---

### Container Fundamentals

**What is a container?**
A container is a lightweight, isolated process that shares the host OS kernel but has its own filesystem, network stack, and process namespace. Containers use Linux kernel features:

| Kernel Feature | Purpose |
|---------------|---------|
| **Namespaces** | Isolation: PID, NET, MNT, UTS, IPC, USER |
| **cgroups** | Resource limits: CPU, memory, I/O |
| **Union filesystems** | Layered image filesystem (overlay2) |
| **Seccomp** | System call filtering |
| **Capabilities** | Fine-grained privilege control |

**OCI Standards (Open Container Initiative):**
- **OCI Image Spec** — defines container image format
- **OCI Runtime Spec** — defines how to run a container (`runc` is the reference implementation)
- **OCI Distribution Spec** — defines registry API for image push/pull

---

### Docker Architecture

```
┌─────────────────────────────────────┐
│           Docker Client             │
│   (docker CLI / API calls)          │
└──────────────┬──────────────────────┘
               │ REST API (Unix socket)
┌──────────────▼──────────────────────┐
│           Docker Daemon             │
│           (dockerd)                 │
│                                     │
│  ┌──────────────────────────────┐   │
│  │    containerd (runtime)      │   │
│  │  ┌────────────────────────┐  │   │
│  │  │  runc (OCI runtime)    │  │   │
│  │  └────────────────────────┘  │   │
│  └──────────────────────────────┘   │
└─────────────────────────────────────┘
```

- `dockerd` — daemon process; manages images, containers, networks, volumes
- `containerd` — container lifecycle management (part of CNCF)
- `runc` — low-level OCI runtime; spawns and runs containers
- Docker socket: `/var/run/docker.sock`

---

### Podman Architecture

Podman is a **daemonless** container engine compatible with Docker CLI:

```
docker CLI → dockerd → containerd → runc
podman CLI →                      → runc/crun
```

Key differences:
| Feature | Docker | Podman |
|---------|--------|--------|
| Daemon | Yes (`dockerd`) | No daemon |
| Root required | Yes (by default) | No (rootless natively) |
| CLI compatibility | `docker` | `docker` alias or `podman` |
| Compose | `docker compose` | `podman-compose` |
| Pods | No (native) | Yes (like K8s pods) |
| Socket | `/var/run/docker.sock` | `/run/user/UID/podman/podman.sock` |

**Install Podman on Kali:**
```bash
sudo apt install podman
```

**Docker alias for Podman:**
```bash
alias docker=podman
```

---

### Container Commands: Docker & Podman

#### Container Lifecycle

| Action | Docker | Podman |
|--------|--------|--------|
| Run container | `docker run` | `podman run` |
| List running | `docker ps` | `podman ps` |
| List all | `docker ps -a` | `podman ps -a` |
| Stop | `docker stop <name>` | `podman stop <name>` |
| Start | `docker start <name>` | `podman start <name>` |
| Restart | `docker restart <name>` | `podman restart <name>` |
| Remove | `docker rm <name>` | `podman rm <name>` |
| Remove (force) | `docker rm -f <name>` | `podman rm -f <name>` |
| Exec into | `docker exec -it <name> bash` | `podman exec -it <name> bash` |
| Logs | `docker logs <name>` | `podman logs <name>` |
| Inspect | `docker inspect <name>` | `podman inspect <name>` |
| Stats | `docker stats` | `podman stats` |
| Top (processes) | `docker top <name>` | `podman top <name>` |
| Pause | `docker pause <name>` | `podman pause <name>` |
| Unpause | `docker unpause <name>` | `podman unpause <name>` |
| Kill | `docker kill <name>` | `podman kill <name>` |

#### Common `docker run` Flags

```bash
docker run [OPTIONS] IMAGE [COMMAND]

-d                    # Detached (background)
--name <name>         # Assign name
-p <host>:<container> # Port mapping
-P                    # Map all exposed ports to random host ports
-v <host>:<cont>      # Bind mount volume
--mount               # More explicit volume/mount syntax
-e VAR=value          # Environment variable
--env-file file       # Load env vars from file
--network <net>       # Attach to network
--rm                  # Auto-remove when stopped
-it                   # Interactive + TTY
--user <uid>          # Run as specific user
--read-only           # Read-only root filesystem
--cap-add <cap>       # Add Linux capability
--cap-drop <cap>      # Drop Linux capability
--security-opt        # Security options (seccomp, apparmor)
--memory 512m         # Memory limit
--cpus 1.5            # CPU limit
--restart always      # Restart policy
--label key=value     # Metadata label
--hostname <name>     # Container hostname
```

**Examples:**
```bash
# Run nginx detached, port 8080→80, named "web"
docker run -d --name web -p 8080:80 nginx

# Interactive Ubuntu shell, auto-remove
docker run --rm -it ubuntu bash

# With env variables and volume
docker run -d \
  --name myapp \
  -e DATABASE_URL=postgres://db/mydb \
  -v /data/app:/app/data \
  -p 3000:3000 \
  myapp:latest

# Rootless Podman run
podman run --rm -it fedora bash
```

---

### Docker Image Management

```bash
docker images                          # List local images
docker image ls                        # Same as above
docker pull nginx:1.25                 # Pull from registry
docker push myrepo/myapp:v1.0          # Push to registry
docker rmi nginx:1.25                  # Remove image
docker image rm nginx:1.25             # Same
docker tag myapp:latest myrepo/myapp:v1.0  # Tag image
docker image prune                     # Remove dangling images
docker image prune -a                  # Remove all unused images
docker history nginx                   # Show image layers
docker save nginx > nginx.tar          # Export image to tar
docker load < nginx.tar                # Import from tar
docker export <container> > cont.tar   # Export container filesystem
docker import cont.tar myimage:tag     # Import container as image
```

**OCI Image Names:**
```
[REGISTRY/][NAMESPACE/]NAME[:TAG][@DIGEST]

nginx                          # → docker.io/library/nginx:latest
nginx:1.25                     # → docker.io/library/nginx:1.25
myuser/myapp:v1.0              # → docker.io/myuser/myapp:v1.0
ghcr.io/org/repo:sha-abc123    # GitHub Container Registry
registry.example.com/img:tag   # Private registry
```

**Registry Authentication:**
```bash
docker login                          # Login to Docker Hub
docker login ghcr.io                  # Login to GitHub registry
docker login registry.example.com     # Login to private registry
docker logout                         # Logout
```

Credentials stored in `~/.docker/config.json`.

---

### Container Networking

#### Network Drivers

| Driver | Description | Use Case |
|--------|-------------|----------|
| **bridge** | Default; virtual bridge on host | Single-host container communication |
| **host** | Container uses host network stack | Performance-critical; no port mapping needed |
| **none** | No networking | Fully isolated containers |
| **overlay** | Multi-host network (Swarm/K8s) | Distributed container communication |
| **macvlan** | Container gets real MAC address | Direct LAN access |

#### Default Bridge Network (`docker0`)

```bash
# Containers on default bridge can communicate via IP only
# NOT via container name (no DNS)

docker run -d --name c1 nginx
docker run -d --name c2 nginx
# c2 cannot reach c1 by name "c1" on default bridge
```

#### User-Defined Bridge Networks

```bash
# Create custom network
docker network create mynet
docker network create --driver bridge --subnet 172.20.0.0/16 mynet

# Run containers on custom network
docker run -d --name c1 --network mynet nginx
docker run -d --name c2 --network mynet nginx
# c2 CAN reach c1 by name "c1" — DNS resolution included!

# Connect/disconnect running containers
docker network connect mynet <container>
docker network disconnect mynet <container>

# List networks
docker network ls

# Inspect network
docker network inspect mynet

# Remove network
docker network rm mynet
docker network prune          # Remove all unused networks
```

#### Port Mapping

```bash
-p 8080:80          # host:container (TCP)
-p 8080:80/tcp      # Explicit TCP
-p 5353:53/udp      # UDP port
-p 127.0.0.1:80:80  # Bind to specific host IP only
-P                  # Map all EXPOSE'd ports to random host ports
```

---

### Container Storage

#### Volume Types

| Type | Syntax | Managed By | Use Case |
|------|--------|------------|----------|
| **Named volume** | `-v mydata:/data` | Docker | Persistent data, databases |
| **Bind mount** | `-v /host/path:/cont/path` | Host OS | Dev: share local code |
| **tmpfs** | `--tmpfs /tmp` | Memory | Sensitive temp data |
| **Anonymous volume** | `-v /data` | Docker (random name) | Throwaway data |

**Named Volumes:**
```bash
docker volume create mydata
docker volume ls
docker volume inspect mydata
docker volume rm mydata
docker volume prune          # Remove unused volumes

# Use in run
docker run -d -v mydata:/var/lib/postgresql/data postgres
```

**Bind Mounts:**
```bash
docker run -d -v $(pwd)/html:/usr/share/nginx/html nginx

# Read-only bind mount
docker run -d -v $(pwd)/config:/etc/nginx/conf.d:ro nginx
```

**--mount syntax (explicit):**
```bash
docker run --mount type=volume,source=mydata,target=/data nginx
docker run --mount type=bind,source=$(pwd),target=/app nginx
docker run --mount type=tmpfs,target=/tmp nginx
```

---

### Container Security

#### Rootless Containers

- **Docker rootless mode:** Run Docker daemon as non-root user
  ```bash
  dockerd-rootless-setuptool.sh install
  export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/docker.sock
  ```
- **Podman rootless:** Works by default; uses user namespaces
  ```bash
  podman run --rm nginx   # No sudo required
  ```

#### Key Security Concepts

**Capabilities:**
```bash
# Drop all capabilities, add only what's needed
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE nginx

# Common capabilities:
# NET_BIND_SERVICE — bind ports < 1024
# NET_ADMIN        — network administration
# SYS_PTRACE       — process tracing (debugging)
# CHOWN            — change file ownership
```

**Seccomp:** System call filtering profile (default profile blocks ~44 syscalls)
```bash
docker run --security-opt seccomp=my-profile.json nginx
docker run --security-opt seccomp=unconfined nginx  # Disable seccomp
```

**AppArmor / SELinux:**
```bash
docker run --security-opt apparmor=docker-default nginx
docker run --security-opt label=type:svirt_lxc_net_t_t nginx
```

**Read-only filesystem:**
```bash
docker run --read-only nginx
# If app needs temp writes:
docker run --read-only --tmpfs /tmp nginx
```

**Non-root user:**
```bash
docker run --user 1000:1000 nginx
# Or set in Dockerfile: USER 1000
```

**Image scanning awareness:**
- Scan images for CVEs: `docker scout`, `trivy`, `grype`, `snyk`
- Don't run as root inside containers
- Use minimal base images (Alpine, distroless)
- Keep base images updated

---

## 702.2 Container Orchestration with Docker Compose

**Weight: 3**

### Key Knowledge Areas
- Write and manage `docker-compose.yml` (Compose v3 format)
- Manage multi-container applications
- Use Docker Compose commands

---

### Docker Compose Overview

Docker Compose defines and runs multi-container applications using a YAML file.

- File: `docker-compose.yml` or `compose.yaml`
- Command: `docker compose` (v2, plugin) or `docker-compose` (v1, standalone)
- Compose Spec: https://compose-spec.io

---

### docker-compose.yml Structure

```yaml
version: "3.9"           # Compose file version (optional in newer spec)

services:                # Define containers
  web:
    image: nginx:1.25
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    networks:
      - frontend
    depends_on:
      - app
    environment:
      - NGINX_HOST=localhost
    restart: unless-stopped

  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: myapp:latest
    environment:
      DATABASE_URL: postgres://db:5432/mydb
    env_file:
      - .env
    networks:
      - frontend
      - backend
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:15
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: mydb
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:                 # Named volumes
  pgdata:
    driver: local

networks:                # Custom networks
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true       # No external access
```

---

### Service Configuration Keys

| Key | Description |
|-----|-------------|
| `image` | Image to use |
| `build` | Build from Dockerfile |
| `ports` | Port mappings `"host:container"` |
| `volumes` | Volume mounts |
| `environment` | Env vars (list or map) |
| `env_file` | Load env from file |
| `networks` | Networks to attach |
| `depends_on` | Start order dependencies |
| `restart` | Restart policy: `no`, `always`, `on-failure`, `unless-stopped` |
| `command` | Override CMD |
| `entrypoint` | Override ENTRYPOINT |
| `healthcheck` | Health check config |
| `deploy` | Deployment constraints (Swarm) |
| `labels` | Metadata labels |
| `user` | Run as user |
| `working_dir` | Working directory |
| `hostname` | Container hostname |
| `extra_hosts` | Add `/etc/hosts` entries |
| `profiles` | Assign to profiles (conditional start) |

---

### Docker Compose Commands

```bash
# Start services (detached)
docker compose up -d

# Start and rebuild images
docker compose up -d --build

# Stop and remove containers
docker compose down

# Stop, remove containers, volumes
docker compose down -v

# Stop, remove containers, images, volumes
docker compose down --rmi all -v

# List running services
docker compose ps

# View logs
docker compose logs
docker compose logs -f          # Follow
docker compose logs -f web      # Follow specific service

# Execute command in service
docker compose exec web bash
docker compose exec db psql -U postgres

# Run one-off command (new container)
docker compose run --rm web pytest

# Scale a service
docker compose up -d --scale web=3

# Pull images
docker compose pull

# Build images
docker compose build

# Restart services
docker compose restart

# Stop services (keep containers)
docker compose stop

# Start stopped services
docker compose start

# Pause/unpause
docker compose pause
docker compose unpause

# View config (merged/resolved)
docker compose config

# Top (processes)
docker compose top
```

---

### Updating Containers with Compose

```bash
# Pull new image version
docker compose pull web

# Recreate container with new image
docker compose up -d web

# Force recreate (even if config unchanged)
docker compose up -d --force-recreate web
```

---

### Environment Variable Handling

**Precedence (highest to lowest):**
1. Shell environment variables
2. `.env` file in project directory
3. `environment:` in compose file
4. `env_file:` in compose file
5. Dockerfile `ENV` instructions

**`.env` file example:**
```bash
POSTGRES_PASSWORD=secret
APP_VERSION=1.2.3
```

**Variable substitution in compose:**
```yaml
services:
  app:
    image: myapp:${APP_VERSION:-latest}   # Default: latest
    environment:
      - DB_PASS=${POSTGRES_PASSWORD}
```

---

### Compose Profiles

Run only selected services:
```yaml
services:
  web:
    image: nginx
    # no profile = always starts

  debug:
    image: busybox
    profiles:
      - debug
```

```bash
docker compose --profile debug up -d
```

---

## 702.3 Container Image Building

**Weight: 5**

### Key Knowledge Areas
- Write Dockerfiles with all standard instructions
- Build, tag, and manage images
- Understand image layering and caching
- Use `.dockerignore`
- Push images to registries

---

### Dockerfile Instructions

#### Complete Reference

```dockerfile
# Comments start with #

# FROM — Base image (REQUIRED, must be first non-comment instruction)
FROM ubuntu:22.04
FROM scratch                    # Empty base (for statically linked binaries)
FROM node:20-alpine AS builder  # Named build stage (multi-stage)

# ARG — Build-time variable (before FROM = global; after FROM = scoped to stage)
ARG VERSION=1.0
ARG BUILDPLATFORM

# ENV — Environment variable (persisted in container)
ENV APP_HOME=/app
ENV NODE_ENV=production PORT=3000

# LABEL — Metadata (key=value pairs)
LABEL maintainer="team@example.com"
LABEL version="1.0" description="My app"

# WORKDIR — Set working directory (creates if not exists)
WORKDIR /app

# COPY — Copy files from build context into image
COPY . .                        # Copy all (respects .dockerignore)
COPY package*.json ./           # Copy specific files
COPY --chown=node:node . .      # Copy with ownership
COPY --from=builder /app/dist . # Copy from another build stage

# ADD — Like COPY but with extras (use COPY unless you need these)
ADD archive.tar.gz /app/        # Auto-extracts tarballs
ADD https://example.com/f.tar / # Downloads URLs (AVOID — use curl instead)

# RUN — Execute command during build (creates new layer)
RUN apt-get update && apt-get install -y \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*   # Clean up in same layer!

RUN --mount=type=cache,target=/root/.npm \
    npm ci --only=production          # BuildKit cache mount

# EXPOSE — Document which ports the container listens on
EXPOSE 80
EXPOSE 80/tcp 53/udp

# USER — Set user for subsequent RUN, CMD, ENTRYPOINT
USER node
USER 1000:1000

# VOLUME — Create mount point (anonymous volume)
VOLUME /data
VOLUME ["/data", "/logs"]

# CMD — Default command to run when container starts
CMD ["nginx", "-g", "daemon off;"]   # Exec form (preferred)
CMD nginx -g "daemon off;"           # Shell form (runs via /bin/sh -c)
CMD ["param1", "param2"]             # As default params for ENTRYPOINT

# ENTRYPOINT — Container entry point (CMD becomes default args)
ENTRYPOINT ["python", "app.py"]      # Exec form (preferred)
ENTRYPOINT python app.py             # Shell form

# HEALTHCHECK — Container health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
HEALTHCHECK NONE                     # Disable inherited healthcheck

# SHELL — Change default shell for shell-form instructions
SHELL ["/bin/bash", "-c"]

# STOPSIGNAL — Signal to stop container
STOPSIGNAL SIGTERM

# ONBUILD — Trigger instruction for child images
ONBUILD COPY . /app
```

---

### CMD vs ENTRYPOINT

| | ENTRYPOINT | CMD |
|--|-----------|-----|
| **Purpose** | Main executable | Default arguments |
| **Override** | `--entrypoint` flag | Arguments after image name |
| **Combined** | ENTRYPOINT = program, CMD = default args | |

```dockerfile
# Pattern 1: CMD only
CMD ["nginx", "-g", "daemon off;"]
# docker run myimage              → nginx -g daemon off;
# docker run myimage bash         → bash

# Pattern 2: ENTRYPOINT only
ENTRYPOINT ["python", "app.py"]
# docker run myimage              → python app.py
# docker run myimage --debug      → python app.py --debug

# Pattern 3: ENTRYPOINT + CMD (best practice for apps)
ENTRYPOINT ["python", "app.py"]
CMD ["--port", "8080"]
# docker run myimage              → python app.py --port 8080
# docker run myimage --port 9090  → python app.py --port 9090
```

**Exec form vs Shell form:**
```dockerfile
# Exec form — no shell; signal handling works properly
CMD ["nginx", "-g", "daemon off;"]

# Shell form — runs as: /bin/sh -c "nginx -g daemon off;"
# Signals go to /bin/sh, NOT to nginx → use exec form!
CMD nginx -g "daemon off;"
```

---

### Image Layering and Caching

Each `RUN`, `COPY`, `ADD` instruction creates a new layer. Layers are cached — if a layer and its dependencies haven't changed, Docker reuses the cache.

**Cache optimization — order matters:**
```dockerfile
# BAD: COPY everything first → any file change invalidates all subsequent layers
FROM node:20-alpine
COPY . .
RUN npm ci

# GOOD: Copy dependency files first → npm ci only re-runs if package.json changes
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./    # ← only re-runs npm ci if this changes
RUN npm ci
COPY . .                 # ← code changes don't affect npm ci layer
```

**Minimize layers:**
```dockerfile
# BAD: 3 separate RUN = 3 layers
RUN apt-get update
RUN apt-get install -y curl
RUN rm -rf /var/lib/apt/lists/*

# GOOD: 1 RUN = 1 layer
RUN apt-get update && apt-get install -y curl \
    && rm -rf /var/lib/apt/lists/*
```

---

### Multi-Stage Builds

Reduces final image size by separating build environment from runtime:

```dockerfile
# Stage 1: Build
FROM golang:1.21 AS builder
WORKDIR /app
COPY go.* ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o myapp ./cmd/myapp

# Stage 2: Runtime (tiny image)
FROM alpine:3.19
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/myapp .
EXPOSE 8080
CMD ["./myapp"]
```

```bash
# Build only up to a specific stage
docker build --target builder -t myapp-builder .
```

---

### .dockerignore

Prevents files from being sent to build context (improves build speed and security):

```
# .dockerignore
.git
.gitignore
node_modules
*.log
*.env
.env*
dist
coverage
__pycache__
*.pyc
.DS_Store
Dockerfile
docker-compose*.yml
README.md
tests/
docs/
```

---

### Build Commands

```bash
# Basic build
docker build -t myapp:latest .

# Build with specific Dockerfile
docker build -f Dockerfile.prod -t myapp:prod .

# Build with build args
docker build --build-arg VERSION=2.0 -t myapp:2.0 .

# Build without cache
docker build --no-cache -t myapp:latest .

# Build specific stage (multi-stage)
docker build --target builder -t myapp:builder .

# Build with BuildKit (recommended; faster, better caching)
DOCKER_BUILDKIT=1 docker build -t myapp:latest .

# BuildKit is default in Docker >= 23.0
docker buildx build -t myapp:latest .

# Multi-platform build
docker buildx build --platform linux/amd64,linux/arm64 -t myapp:latest --push .
```

---

### Complete Dockerfile Example: Python Flask App

```dockerfile
FROM python:3.11-slim AS base

# Set environment
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Install OS dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies separately (cache layer)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create non-root user
RUN useradd --no-create-home --shell /bin/false appuser
USER appuser

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=10s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')"

ENTRYPOINT ["python"]
CMD ["app.py"]
```

---

### Image Security Best Practices

| Practice | Why |
|---------|-----|
| Use minimal base images (Alpine, distroless, slim) | Reduce attack surface |
| Pin base image tags (`nginx:1.25.3` not `nginx:latest`) | Reproducible builds |
| Run as non-root user | Limit container escape impact |
| Remove unnecessary tools from final image | Less attack surface |
| Use multi-stage builds | Keep build tools out of runtime image |
| Scan images with Trivy/Snyk | Find known CVEs |
| Don't embed secrets in image | Use env vars or secrets manager |
| Use `.dockerignore` | Don't include sensitive files in context |

```bash
# Scan with Trivy (install: apt install trivy)
trivy image myapp:latest

# Scan with Docker Scout
docker scout cves myapp:latest
```
