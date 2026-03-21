# Girus Warm-Up Exercises — LPIC-3 305 Virtualization

Practice Docker and container fundamentals interactively in Girus **before** working through the full 305 labs.
Girus provides an in-browser terminal with guided tasks and automatic validation — no setup required.

> **Prerequisites:** Girus cluster running locally.
>
> ```bash
> # Verify Girus is running
> girus list clusters
> # Expected: girus cluster listed as active
>
> # Open the Girus web interface
> xdg-open http://localhost:8000
> ```

---

## Warm-Up Index

| Exercise | Girus Lab ID | Duration | Before 305 Lab |
|----------|-------------|----------|----------------|
| [WU-1: Docker Fundamentals](#wu-1-docker-fundamentals) | `docker-fundamentos` | 20 min | Lab 5 (Docker), Lab 6 (Docker Networking) |
| [WU-2: Container Management](#wu-2-container-management) | `docker-gerenciamento-containers` | 25 min | Lab 5, Lab 6 |
| [WU-3: Docker Compose](#wu-3-docker-compose) | `docker-compose` | 25 min | Lab 6 (multi-service) |

**Total warm-up time:** ~70 minutes

---

## WU-1: Docker Fundamentals

**Girus Lab:** `docker-fundamentos` | **Duration:** 20 min | **Prepares you for:** 305 Lab 5, Lab 6

### Launch

```bash
girus lab start docker-fundamentos
# Then open http://localhost:8000 and follow guided tasks in the browser terminal
```

### What You Will Practice

- Pulling images from Docker Hub
- Running containers in foreground and background (`-d`)
- Listing, stopping, starting, and removing containers
- Basic image management (`docker images`, `docker rmi`)
- Understanding the container lifecycle (created → running → stopped → removed)

### Step-by-Step Guide (do these inside the Girus terminal)

**Step 1 — Verify Docker installation**

```bash
docker version
docker info | grep -E "Server Version|Storage Driver|Operating System|Containers|Images"
```

Expected output:

```
Server Version: 24.x.x
Storage Driver: overlay2
Operating System: Linux
Containers: 0
Images: 0
```

**Step 2 — Pull an image**

```bash
docker pull nginx:alpine
docker pull alpine:latest
docker images
```

Expected output:

```
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
nginx        alpine    <id>           2 weeks ago    42MB
alpine       latest    <id>           4 weeks ago    7.8MB
```

**Step 3 — Run a container in the foreground**

```bash
docker run --rm alpine echo "Hello from Alpine container"
```

Expected output:

```
Hello from Alpine container
```

> `--rm` removes the container automatically after it exits.

**Step 4 — Run a container in the background**

```bash
docker run -d --name web-test -p 8080:80 nginx:alpine
docker ps
```

Expected output:

```
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                  NAMES
<id>           nginx:alpine   "/docker-entrypoint.…"   5 seconds ago   Up 4 seconds   0.0.0.0:8080->80/tcp   web-test
```

**Step 5 — Test the running container**

```bash
curl -s http://localhost:8080 | head -5
```

Expected output:

```html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

**Step 6 — Inspect container details**

```bash
docker inspect web-test | grep -A5 '"IPAddress"'
docker inspect web-test | grep -A3 '"Ports"'
docker stats web-test --no-stream
```

**Step 7 — Container lifecycle**

```bash
# Stop container
docker stop web-test
docker ps           # no running containers
docker ps -a        # container still exists, status=Exited

# Restart it
docker start web-test
docker ps

# Pause and unpause
docker pause web-test
docker ps           # STATUS shows "Up X seconds (Paused)"
docker unpause web-test
```

**Step 8 — Clean up**

```bash
docker stop web-test
docker rm web-test
docker rmi nginx:alpine alpine:latest
docker ps -a
docker images
```

Expected output:

```
CONTAINER ID   IMAGE   COMMAND   CREATED   STATUS   PORTS   NAMES
(empty)

REPOSITORY   TAG   IMAGE ID   CREATED   SIZE
(empty)
```

### Validation Checklist

- [ ] Can pull an image and list it with `docker images`
- [ ] Can run a detached container with `-d` and map ports with `-p`
- [ ] Understands `docker ps` vs `docker ps -a` (running vs all)
- [ ] Can stop, start, pause, and remove containers
- [ ] Connects Docker lifecycle to Topic 352 (Container Runtime)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Cannot connect to Docker daemon` | Docker service not running | `sudo systemctl start docker` |
| Port already in use | Something already on port 8080 | Change to `-p 9090:80` |
| `No such container` | Container was removed with `--rm` | Remove `--rm` flag to persist |
| Image pull slow/timeout | Network/DNS issue | Try `docker pull alpine` (smaller image first) |

### Cleanup

```bash
docker stop $(docker ps -q) 2>/dev/null || true
docker rm $(docker ps -aq) 2>/dev/null || true
docker rmi $(docker images -q) 2>/dev/null || true
```

---

## WU-2: Container Management

**Girus Lab:** `docker-gerenciamento-containers` | **Duration:** 25 min | **Prepares you for:** 305 Lab 5, Lab 6

### Launch

```bash
girus lab start docker-gerenciamento-containers
# Then open http://localhost:8000 and follow guided tasks in the browser terminal
```

### What You Will Practice

- Executing commands inside running containers with `docker exec`
- Viewing container logs with `docker logs`
- Copying files between host and container
- Container resource constraints (CPU, memory limits)
- Building a custom image with `docker build`

### Step-by-Step Guide (do these inside the Girus terminal)

**Step 1 — Start a persistent container**

```bash
docker run -d --name mgmt-lab \
  -e MY_VAR="hello305" \
  nginx:alpine

docker ps
```

**Step 2 — Execute commands inside the container**

```bash
# Single command
docker exec mgmt-lab hostname
docker exec mgmt-lab env | grep MY_VAR

# Interactive shell
docker exec -it mgmt-lab sh
```

Inside the container shell:

```sh
# These run INSIDE the container
ls /etc/nginx/
cat /etc/nginx/nginx.conf | head -20
exit
```

**Step 3 — View logs**

```bash
# Show all logs
docker logs mgmt-lab

# Follow logs (like tail -f)
docker logs -f mgmt-lab &
LOG_PID=$!

# Generate some log entries by hitting the server
curl -s http://$(docker inspect -f '{{.NetworkSettings.IPAddress}}' mgmt-lab)/ > /dev/null
sleep 1

# Stop following
kill $LOG_PID 2>/dev/null

# Show logs with timestamps
docker logs --timestamps mgmt-lab | tail -5
```

Expected output (access log):

```
172.17.0.1 - - [21/Mar/2026:10:00:00 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/7.88.1" "-"
```

**Step 4 — Copy files between host and container**

```bash
# Copy from host to container
echo "Custom config added by lab" > /tmp/lab-config.txt
docker cp /tmp/lab-config.txt mgmt-lab:/tmp/lab-config.txt

# Verify inside container
docker exec mgmt-lab cat /tmp/lab-config.txt

# Copy from container to host
docker cp mgmt-lab:/etc/nginx/nginx.conf /tmp/nginx-backup.conf
ls -la /tmp/nginx-backup.conf
head -10 /tmp/nginx-backup.conf
```

**Step 5 — Resource constraints**

```bash
# Run a container with CPU and memory limits
docker run -d --name limited-container \
  --memory="128m" \
  --memory-swap="128m" \
  --cpus="0.5" \
  alpine sleep 600

# Inspect limits
docker inspect limited-container | grep -E '"Memory"|"NanoCpus"'
```

Expected output:

```
"Memory": 134217728,    (128MB in bytes)
"NanoCpus": 500000000,  (0.5 CPUs)
```

```bash
# Real-time stats
docker stats limited-container --no-stream
```

**Step 6 — Build a custom image**

```bash
mkdir -p /tmp/myapp

cat > /tmp/myapp/Dockerfile <<'EOF'
FROM alpine:latest
LABEL maintainer="lpic3-305-lab"
RUN apk add --no-cache curl bash
WORKDIR /app
COPY index.html .
CMD ["sh", "-c", "echo 'Container running'; sleep infinity"]
EOF

echo "<h1>Custom LPIC-3 305 App</h1>" > /tmp/myapp/index.html

docker build -t myapp:v1 /tmp/myapp/
docker images myapp
```

Expected output:

```
REPOSITORY   TAG   IMAGE ID       CREATED          SIZE
myapp        v1    <id>           5 seconds ago    12.5MB
```

**Step 7 — Image history and layers**

```bash
docker history myapp:v1
docker inspect myapp:v1 | grep -A5 '"Layers"'
```

**Step 8 — Run and test custom image**

```bash
docker run -d --name myapp-test myapp:v1
docker exec myapp-test curl --version
docker exec myapp-test ls /app/
docker logs myapp-test
```

Expected output:

```
Container running
```

### Validation Checklist

- [ ] Can use `docker exec -it` to get an interactive shell in a running container
- [ ] Can use `docker logs -f` to follow container output
- [ ] Can copy files with `docker cp` both directions (host→container and container→host)
- [ ] Can apply `--memory` and `--cpus` limits and verify them with `docker inspect`
- [ ] Can write a basic `Dockerfile` (FROM, RUN, COPY, CMD) and build an image
- [ ] Connects image layers to Topic 352 — understanding COW (copy-on-write) storage

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `exec: no such file or directory` | Shell not in image | Use `sh` instead of `bash` for Alpine |
| `docker cp` fails | Container stopped | Start container first, or use `docker create` |
| Build fails at `COPY` | File not in build context | Ensure file is in the directory passed to `docker build` |
| Memory limit not working | cgroups not available | Verify kernel has cgroup memory support: `cat /proc/cgroups` |

### Cleanup

```bash
docker stop mgmt-lab limited-container myapp-test 2>/dev/null || true
docker rm mgmt-lab limited-container myapp-test 2>/dev/null || true
docker rmi myapp:v1 2>/dev/null || true
rm -rf /tmp/myapp /tmp/lab-config.txt /tmp/nginx-backup.conf
```

---

## WU-3: Docker Compose

**Girus Lab:** `docker-compose` | **Duration:** 25 min | **Prepares you for:** 305 Lab 6 (multi-service)

### Launch

```bash
girus lab start docker-compose
# Then open http://localhost:8000 and follow guided tasks in the browser terminal
```

### What You Will Practice

- Writing `docker-compose.yml` for multi-service applications
- Managing the full stack lifecycle: `up`, `down`, `ps`, `logs`
- Service dependencies with `depends_on`
- Volumes and environment variables in Compose
- Scaling services with `docker compose up --scale`

### Step-by-Step Guide (do these inside the Girus terminal)

**Step 1 — Verify Compose installation**

```bash
docker compose version
# or
docker-compose --version
```

Expected output:

```
Docker Compose version v2.x.x
```

**Step 2 — Create a multi-service project**

```bash
mkdir -p /tmp/compose-lab/html
cd /tmp/compose-lab

cat > html/index.html <<'EOF'
<!DOCTYPE html>
<html><body>
<h1>LPIC-3 305 Compose Lab</h1>
<p>Served by nginx, cached by redis</p>
</body></html>
EOF
```

**Step 3 — Write the Compose file**

```bash
cat > docker-compose.yml <<'EOF'
version: "3.8"

services:
  web:
    image: nginx:alpine
    ports:
      - "8090:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    depends_on:
      - cache
    environment:
      - NGINX_HOST=localhost
    restart: unless-stopped

  cache:
    image: redis:7-alpine
    ports:
      - "6390:6379"
    volumes:
      - redis-data:/data
    restart: unless-stopped

  monitor:
    image: alpine
    command: sh -c "while true; do echo 'Stack alive at' $$(date); sleep 10; done"
    depends_on:
      - web
      - cache

volumes:
  redis-data:
EOF
```

**Step 4 — Start the stack**

```bash
docker compose up -d
```

Expected output:

```
[+] Running 4/4
 ✔ Network compose-lab_default    Created
 ✔ Container compose-lab-cache-1  Started
 ✔ Container compose-lab-web-1    Started
 ✔ Container compose-lab-monitor-1  Started
```

**Step 5 — Inspect the running stack**

```bash
docker compose ps
```

Expected output:

```
NAME                      IMAGE          COMMAND                  SERVICE   CREATED         STATUS         PORTS
compose-lab-cache-1       redis:7-alpine "docker-entrypoint.s…"  cache     10 seconds ago  Up 9 seconds   0.0.0.0:6390->6379/tcp
compose-lab-monitor-1     alpine         "sh -c 'while true; …"  monitor   10 seconds ago  Up 9 seconds
compose-lab-web-1         nginx:alpine   "/docker-entrypoint.…"  web       10 seconds ago  Up 9 seconds   0.0.0.0:8090->80/tcp
```

**Step 6 — Test services**

```bash
# Test nginx
curl -s http://localhost:8090

# Test redis
docker compose exec cache redis-cli ping
```

Expected outputs:

```html
<!DOCTYPE html>
<html><body>
<h1>LPIC-3 305 Compose Lab</h1>
...

PONG
```

**Step 7 — View logs**

```bash
# All services
docker compose logs --tail=10

# Specific service
docker compose logs web --tail=5
docker compose logs monitor
```

**Step 8 — Execute inside a service**

```bash
# Run a command in the cache service
docker compose exec cache redis-cli SET testkey "lpic3-305"
docker compose exec cache redis-cli GET testkey
```

Expected output:

```
OK
"lpic3-305"
```

**Step 9 — Scale a service**

```bash
# Scale monitor service to 3 instances
docker compose up -d --scale monitor=3
docker compose ps
```

Expected output:

```
compose-lab-monitor-1   ...  Up
compose-lab-monitor-2   ...  Up
compose-lab-monitor-3   ...  Up
```

**Step 10 — Update a service (rolling)**

```bash
# Edit the HTML
echo "<h1>Updated v2!</h1>" > html/index.html

# Recreate only the web service
docker compose up -d --no-deps web
curl -s http://localhost:8090
```

**Step 11 — Stop and remove the stack**

```bash
# Stop without removing
docker compose stop

# Start again
docker compose start

# Full teardown (containers + networks; volumes kept)
docker compose down

# Teardown including volumes
docker compose down -v
```

Expected output (`down`):

```
[+] Running 4/4
 ✔ Container compose-lab-monitor-1  Removed
 ✔ Container compose-lab-web-1      Removed
 ✔ Container compose-lab-cache-1    Removed
 ✔ Network compose-lab_default      Removed
```

### Validation Checklist

- [ ] Can write a valid `docker-compose.yml` with at least 2 services, ports, volumes, and `depends_on`
- [ ] Can bring a stack up/down with `docker compose up -d` and `docker compose down -v`
- [ ] Can view per-service logs with `docker compose logs <service>`
- [ ] Can exec into a service with `docker compose exec <service> <cmd>`
- [ ] Understands `depends_on` for startup ordering (but not health-check based ordering)
- [ ] Connects multi-service Compose to Topic 352 (container orchestration fundamentals)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `yaml.scanner.ScannerError` | Indentation error in YAML | Use spaces not tabs; validate with `docker compose config` |
| Port already allocated | Another service on port 8090 | Change to `-p 9090:80` |
| `depends_on` does not wait for ready | Compose only waits for container start, not app ready | Use health checks or retry logic |
| Volume data persists unexpectedly | `docker compose down` without `-v` | Use `docker compose down -v` to remove volumes |

### Cleanup

```bash
cd /tmp/compose-lab && docker compose down -v 2>/dev/null || true
cd /tmp && rm -rf compose-lab
```

---

## Summary

| Warm-Up | Girus Lab | Key Skills Practiced | 305 Lab Link |
|---------|-----------|---------------------|-------------|
| WU-1 | `docker-fundamentos` | pull, run, ps, stop, rm, lifecycle | Lab 5 (Container Runtime) |
| WU-2 | `docker-gerenciamento-containers` | exec, logs, cp, resource limits, Dockerfile | Lab 5, Lab 6 |
| WU-3 | `docker-compose` | compose YAML, up/down, scale, exec, volumes | Lab 6 (Multi-service) |
