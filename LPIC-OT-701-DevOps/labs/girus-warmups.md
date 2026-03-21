# Girus Warm-Up Exercises — LPIC-OT 701 DevOps Tools Engineer

Practice Docker, Docker Compose, and Kubernetes interactively in Girus **before** working through the full 701 labs.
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

| Exercise | Girus Lab ID | Duration | Before 701 Lab |
|----------|-------------|----------|----------------|
| [WU-1: Docker Fundamentals](#wu-1-docker-fundamentals) | `docker-fundamentos` | 20 min | Lab 1 (702.1 Docker) |
| [WU-2: Container Management](#wu-2-container-management) | `docker-gerenciamento-containers` | 25 min | Lab 1, Lab 2 (702.1) |
| [WU-3: Docker Compose](#wu-3-docker-compose) | `docker-compose` | 25 min | Lab 3 (702.2 Compose) |
| [WU-4: Kubernetes Fundamentals](#wu-4-kubernetes-fundamentals) | `kubernetes-fundamentos` | 15 min | Lab 4 (703.1 K8s) |
| [WU-5: Kubernetes Deployments](#wu-5-kubernetes-deployments) | `kubernetes-deployments` | 35 min | Lab 5 (703.2 Deployments) |

**Total warm-up time:** ~2 hours

---

## WU-1: Docker Fundamentals

**Girus Lab:** `docker-fundamentos` | **Duration:** 20 min | **Prepares you for:** 701 Lab 1 (702.1)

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
- The container lifecycle from a DevOps perspective

### Step-by-Step Guide (do these inside the Girus terminal)

**Step 1 — Verify Docker and check system info**

```bash
docker version
docker info | grep -E "Server Version|Containers|Images|Storage Driver"
```

Expected output:

```
Server Version: 24.x.x
Containers: 0
Images: 0
Storage Driver: overlay2
```

**Step 2 — Pull and inspect images**

```bash
docker pull nginx:alpine
docker pull redis:7-alpine
docker images
docker inspect nginx:alpine | grep -E '"Os"|"Architecture"|"Created"'
```

Expected output:

```
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
nginx        alpine    <id>           2 weeks ago    42MB
redis        7-alpine  <id>           1 week ago     38MB
```

**Step 3 — Run containers**

```bash
# Detached nginx
docker run -d --name devops-web -p 8080:80 nginx:alpine

# Test it
curl -s http://localhost:8080 | grep "<title>"
```

Expected output:

```html
<title>Welcome to nginx!</title>
```

**Step 4 — Container status and inspection**

```bash
docker ps
docker inspect devops-web | grep -E '"IPAddress"|"Gateway"' | head -4
docker stats devops-web --no-stream
```

**Step 5 — Container lifecycle for CI/CD context**

```bash
# Stop (graceful SIGTERM + wait)
docker stop devops-web
docker ps -a   # shows Exited

# Restart
docker start devops-web
docker ps      # shows Up

# Pause/Unpause (useful for maintenance windows)
docker pause devops-web
docker ps      # shows Up (Paused)
docker unpause devops-web
```

**Step 6 — Image tagging (registry workflow)**

```bash
# Tag an image (simulates pushing to a registry)
docker tag nginx:alpine myregistry/lpic-701/web:v1.0
docker images | grep myregistry
```

Expected output:

```
myregistry/lpic-701/web   v1.0    <same id>   2 weeks ago   42MB
```

**Step 7 — Cleanup**

```bash
docker stop devops-web
docker rm devops-web
docker rmi nginx:alpine redis:7-alpine myregistry/lpic-701/web:v1.0
docker ps -a
docker images
```

### Validation Checklist

- [ ] Can pull images and inspect their metadata with `docker inspect`
- [ ] Can run detached containers and map ports
- [ ] Understands stop vs pause — relevant for zero-downtime deployments
- [ ] Can tag images following a registry naming convention (`registry/namespace/repo:tag`)
- [ ] Connects container lifecycle to Topic 702.1 (Docker operations in CI/CD)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Cannot connect to Docker daemon` | Docker service not running | `sudo systemctl start docker` |
| Port already in use | Conflict on port 8080 | Change to `-p 9090:80` |
| Tag push fails | No registry running | `docker push` requires a running registry; use `docker save` locally |

### Cleanup

```bash
docker stop $(docker ps -q) 2>/dev/null || true
docker rm $(docker ps -aq) 2>/dev/null || true
docker rmi $(docker images -q) 2>/dev/null || true
```

---

## WU-2: Container Management

**Girus Lab:** `docker-gerenciamento-containers` | **Duration:** 25 min | **Prepares you for:** 701 Lab 1, Lab 2

### Launch

```bash
girus lab start docker-gerenciamento-containers
# Then open http://localhost:8000 and follow guided tasks in the browser terminal
```

### What You Will Practice

- Executing commands inside containers (`docker exec`)
- Log management and streaming (`docker logs`)
- Copying files between host and container
- Building custom images with `Dockerfile`
- Resource limits — memory and CPU constraints in production

### Step-by-Step Guide (do these inside the Girus terminal)

**Step 1 — Launch a management target**

```bash
docker run -d --name mgmt701 \
  -e APP_ENV="production" \
  -e APP_VERSION="1.0.0" \
  nginx:alpine

docker ps
```

**Step 2 — Exec into the container**

```bash
# Non-interactive command
docker exec mgmt701 env | grep APP_
docker exec mgmt701 hostname
docker exec mgmt701 id

# Interactive shell
docker exec -it mgmt701 sh
```

Inside the container:

```sh
nginx -v
ps aux
ls /etc/nginx/conf.d/
cat /etc/nginx/nginx.conf | head -20
exit
```

**Step 3 — Log management**

```bash
# Generate traffic
NGINX_IP=$(docker inspect -f '{{.NetworkSettings.IPAddress}}' mgmt701)
for i in $(seq 1 5); do curl -s http://$NGINX_IP/ > /dev/null; done

# View logs
docker logs mgmt701
docker logs --tail 3 mgmt701
docker logs --since 1m mgmt701
docker logs --timestamps mgmt701 | tail -5
```

Expected output (access log):

```
172.17.0.1 - - [21/Mar/2026:10:00:01 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/7.88.1" "-"
```

**Step 4 — File operations**

```bash
# Host to container
cat > /tmp/custom.conf <<'EOF'
# Custom nginx config for LPIC 701
server_tokens off;
EOF
docker cp /tmp/custom.conf mgmt701:/tmp/custom.conf
docker exec mgmt701 cat /tmp/custom.conf

# Container to host
docker cp mgmt701:/etc/nginx/nginx.conf /tmp/nginx-701.conf
head -15 /tmp/nginx-701.conf
```

**Step 5 — Build a DevOps-style image**

```bash
mkdir -p /tmp/devopsapp

cat > /tmp/devopsapp/Dockerfile <<'EOF'
FROM alpine:3.18
LABEL maintainer="devops@lpic701.lab"
LABEL version="1.0.0"

RUN apk add --no-cache \
    curl \
    jq \
    bash \
    git

WORKDIR /app

COPY entrypoint.sh .
RUN chmod +x entrypoint.sh

ENV APP_NAME="lpic701-app"
ENV LOG_LEVEL="info"

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD curl -f http://localhost/ || exit 1

ENTRYPOINT ["./entrypoint.sh"]
EOF

cat > /tmp/devopsapp/entrypoint.sh <<'EOF'
#!/bin/bash
echo "[$(date)] Starting $APP_NAME (log_level=$LOG_LEVEL)"
echo "[$(date)] Container ID: $(hostname)"
echo "[$(date)] Alpine version: $(cat /etc/alpine-release)"
exec sleep infinity
EOF

docker build -t lpic701-app:v1.0 /tmp/devopsapp/
docker images lpic701-app
```

Expected output:

```
REPOSITORY    TAG   IMAGE ID       CREATED         SIZE
lpic701-app   v1.0  <id>           5 seconds ago   18MB
```

**Step 6 — Run and test the custom image**

```bash
docker run -d --name app701 \
  -e LOG_LEVEL="debug" \
  lpic701-app:v1.0

docker logs app701
docker exec app701 jq --version
docker exec app701 git --version
```

**Step 7 — Resource constraints (production-relevant)**

```bash
docker run -d --name constrained \
  --memory="64m" \
  --memory-reservation="32m" \
  --cpus="0.25" \
  alpine sleep 600

docker inspect constrained | grep -E '"Memory"|"CpuShares"|"NanoCpus"'
docker stats constrained --no-stream
```

### Validation Checklist

- [ ] Can exec into a container interactively and run diagnostic commands
- [ ] Can use `docker logs --since`, `--tail`, and `--timestamps` for log triage
- [ ] Can copy config files into a container for testing without rebuilding the image
- [ ] Can write a `Dockerfile` with `LABEL`, `HEALTHCHECK`, `ENV`, and `ENTRYPOINT`
- [ ] Can set and verify memory/CPU limits — critical for production container management
- [ ] Connects skills to Topic 702.1 (container lifecycle management in DevOps workflows)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `OCI runtime exec failed` | Shell not available | Alpine uses `sh`, not `bash` unless installed |
| `HEALTHCHECK` shows `starting` | Check interval not elapsed | Wait 30s or reduce `--interval` |
| Build fails at `COPY` | File not in build context | Ensure files are in `/tmp/devopsapp/` |

### Cleanup

```bash
docker stop mgmt701 app701 constrained 2>/dev/null || true
docker rm mgmt701 app701 constrained 2>/dev/null || true
docker rmi lpic701-app:v1.0 2>/dev/null || true
rm -rf /tmp/devopsapp /tmp/custom.conf /tmp/nginx-701.conf
```

---

## WU-3: Docker Compose

**Girus Lab:** `docker-compose` | **Duration:** 25 min | **Prepares you for:** 701 Lab 3 (702.2)

### Launch

```bash
girus lab start docker-compose
# Then open http://localhost:8000 and follow guided tasks in the browser terminal
```

### What You Will Practice

- Writing production-style `docker-compose.yml`
- Stack lifecycle: `up`, `down`, `restart`, `scale`
- Environment variables and `.env` files
- Health checks in Compose
- Service dependencies and networking

### Step-by-Step Guide (do these inside the Girus terminal)

**Step 1 — Create a DevOps stack**

```bash
mkdir -p /tmp/devops-stack/html
cd /tmp/devops-stack

# App HTML
cat > html/index.html <<'EOF'
<h1>701 DevOps Stack</h1>
<p>web + cache + worker</p>
EOF

# Environment file
cat > .env <<'EOF'
COMPOSE_PROJECT_NAME=devops701
REDIS_PASSWORD=secret123
APP_ENV=staging
APP_PORT=8091
EOF
```

**Step 2 — Write the Compose file**

```bash
cat > docker-compose.yml <<'EOF'
version: "3.8"

services:
  web:
    image: nginx:alpine
    ports:
      - "${APP_PORT}:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    depends_on:
      cache:
        condition: service_healthy
    environment:
      - APP_ENV=${APP_ENV}
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost/"]
      interval: 10s
      timeout: 3s
      retries: 3
    restart: unless-stopped

  cache:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD}
    ports:
      - "6391:6379"
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3
    restart: unless-stopped

  worker:
    image: alpine
    command: >
      sh -c "while true; do
        echo \"[worker] $$(date) - processing tasks\";
        sleep 5;
      done"
    depends_on:
      - cache
    environment:
      - APP_ENV=${APP_ENV}
    restart: unless-stopped

volumes:
  redis-data:

networks:
  default:
    name: devops701-net
EOF
```

**Step 3 — Start the stack**

```bash
docker compose up -d
docker compose ps
```

Expected output:

```
NAME                    IMAGE          SERVICE   STATUS          PORTS
devops701-cache-1       redis:7-alpine cache     Up (healthy)    0.0.0.0:6391->6379/tcp
devops701-web-1         nginx:alpine   web       Up (healthy)    0.0.0.0:8091->80/tcp
devops701-worker-1      alpine         worker    Up
```

**Step 4 — Test the stack**

```bash
# Test web
curl -s http://localhost:8091

# Test cache
docker compose exec cache redis-cli -a secret123 ping
docker compose exec cache redis-cli -a secret123 SET deploy_version "v1.0"
docker compose exec cache redis-cli -a secret123 GET deploy_version
```

Expected output:

```
PONG
OK
"v1.0"
```

**Step 5 — View and filter logs**

```bash
# All services (follow)
docker compose logs --tail=5

# Per-service
docker compose logs worker --tail=10

# Since a timestamp
docker compose logs --since=1m cache
```

**Step 6 — Simulate a rolling update**

```bash
# Update HTML without downtime
echo "<h1>701 DevOps Stack v2</h1>" > html/index.html

# Recreate only web (other services keep running)
docker compose up -d --no-deps web

# Verify update
curl -s http://localhost:8091
```

**Step 7 — Scale the worker**

```bash
docker compose up -d --scale worker=3
docker compose ps
```

Expected output:

```
devops701-worker-1   ...  Up
devops701-worker-2   ...  Up
devops701-worker-3   ...  Up
```

**Step 8 — Inspect the network**

```bash
docker network ls | grep devops701
docker network inspect devops701-net | grep -A5 '"Containers"'
```

**Step 9 — Tear down**

```bash
docker compose down -v
docker network ls | grep devops701 || echo "Network removed"
docker volume ls | grep redis-data || echo "Volume removed"
```

### Validation Checklist

- [ ] Can use `.env` files with variable substitution in `docker-compose.yml`
- [ ] Can configure `healthcheck` and use `depends_on: condition: service_healthy`
- [ ] Can perform a partial update with `--no-deps` without stopping the whole stack
- [ ] Can scale services with `--scale` and verify with `docker compose ps`
- [ ] Understands Compose networking (custom network names, DNS by service name)
- [ ] Connects to Topic 702.2 (Docker Compose in CI/CD delivery pipelines)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Variable not set` | `.env` file missing or wrong directory | Run `docker compose config` to verify |
| Health check keeps failing | Redis password wrong in check command | Match `REDIS_PASSWORD` exactly |
| `depends_on condition` not supported | Old Compose version (v1) | Use `docker compose` (v2) not `docker-compose` |
| Port conflict on 8091 | Another process using the port | Change `APP_PORT` in `.env` |

### Cleanup

```bash
cd /tmp/devops-stack && docker compose down -v 2>/dev/null || true
cd /tmp && rm -rf devops-stack
```

---

## WU-4: Kubernetes Fundamentals

**Girus Lab:** `kubernetes-fundamentos` | **Duration:** 15 min | **Prepares you for:** 701 Lab 4 (703.1)

### Launch

```bash
girus lab start kubernetes-fundamentos
# Then open http://localhost:8000 and follow guided tasks in the browser terminal
```

### What You Will Practice

- Cluster architecture inspection
- Namespaces and resource organization
- Creating and managing Pods
- Using labels, selectors, and annotations
- Understanding the control plane (API server, scheduler, etcd)

### Step-by-Step Guide (do these inside the Girus terminal)

**Step 1 — Inspect the cluster**

```bash
kubectl cluster-info
kubectl get nodes -o wide
```

Expected output:

```
Kubernetes control plane is running at https://127.0.0.1:6443
CoreDNS is running at https://127.0.0.1:6443/.../kube-dns:dns/proxy

NAME                  STATUS   ROLES           AGE   VERSION
girus-control-plane   Ready    control-plane   5m    v1.27.x
```

**Step 2 — Explore namespaces**

```bash
kubectl get namespaces
kubectl get all -n kube-system | head -20
```

Expected output:

```
NAME              STATUS   AGE
default           Active   5m
kube-node-lease   Active   5m
kube-public       Active   5m
kube-system       Active   5m
```

**Step 3 — Create a namespace for this lab**

```bash
kubectl create namespace devops701
kubectl get ns devops701
```

**Step 4 — Create a Pod with labels**

```bash
kubectl run webapp \
  --image=nginx:alpine \
  --namespace=devops701 \
  --labels="app=webapp,env=dev,team=devops" \
  --restart=Never

kubectl get pod webapp -n devops701
```

Expected output:

```
NAME     READY   STATUS    RESTARTS   AGE
webapp   1/1     Running   0          10s
```

**Step 5 — Inspect the Pod**

```bash
kubectl describe pod webapp -n devops701
kubectl get pod webapp -n devops701 -o yaml | grep -A10 "labels:"
kubectl logs webapp -n devops701 | head -5
```

**Step 6 — Label selectors**

```bash
# Create a second pod with different labels
kubectl run db \
  --image=redis:7-alpine \
  --namespace=devops701 \
  --labels="app=db,env=dev,team=devops" \
  --restart=Never

# Select by label
kubectl get pods -n devops701 -l team=devops
kubectl get pods -n devops701 -l app=webapp
kubectl get pods -n devops701 --show-labels
```

Expected output:

```
NAME     READY   STATUS    RESTARTS   AGE   LABELS
db       1/1     Running   0          5s    app=db,env=dev,team=devops
webapp   1/1     Running   0          30s   app=webapp,env=dev,team=devops
```

**Step 7 — Exec into a Pod**

```bash
kubectl exec -it webapp -n devops701 -- sh
```

Inside the Pod:

```sh
nginx -v
hostname
env | grep KUBERNETES
exit
```

**Step 8 — Resource manifests**

```bash
# Export running pod as YAML template
kubectl get pod webapp -n devops701 -o yaml > /tmp/webapp-manifest.yaml
head -30 /tmp/webapp-manifest.yaml
```

**Step 9 — Annotations**

```bash
kubectl annotate pod webapp -n devops701 \
  "deployment.kubernetes.io/revision"="1" \
  "description"="LPIC 701 test pod"

kubectl describe pod webapp -n devops701 | grep -A5 "Annotations:"
```

### Validation Checklist

- [ ] Can inspect cluster health with `kubectl cluster-info` and `kubectl get nodes`
- [ ] Can create namespaces and understand resource isolation
- [ ] Can create Pods with labels and query them with `-l` selectors
- [ ] Can exec into a Pod and run diagnostics
- [ ] Understands annotations vs labels (identity vs metadata)
- [ ] Connects namespace isolation to Topic 703.1 (Kubernetes architecture in DevOps)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Unable to connect to server` | Girus cluster not running | `girus list clusters` to verify |
| Pod stuck in `ContainerCreating` | Image pull issue in Girus cluster | Wait 30s; check `kubectl describe pod` |
| `Error from server (NotFound)` | Wrong namespace | Add `-n devops701` to the command |

### Cleanup

```bash
kubectl delete namespace devops701
rm -f /tmp/webapp-manifest.yaml
```

---

## WU-5: Kubernetes Deployments

**Girus Lab:** `kubernetes-deployments` | **Duration:** 35 min | **Prepares you for:** 701 Lab 5 (703.2)

### Launch

```bash
girus lab start kubernetes-deployments
# Then open http://localhost:8000 and follow guided tasks in the browser terminal
```

### What You Will Practice

- Creating and managing Deployments
- Rolling updates and rollbacks — core DevOps skills
- Scaling Deployments manually and with HPA
- Deployment strategies (RollingUpdate vs Recreate)
- Exposing Deployments with Services

### Step-by-Step Guide (do these inside the Girus terminal)

**Step 1 — Create a namespace**

```bash
kubectl create namespace deploy701
```

**Step 2 — Create a Deployment**

```bash
kubectl create deployment webapp \
  --image=nginx:1.24-alpine \
  --replicas=3 \
  --namespace=deploy701

kubectl get deployment webapp -n deploy701
kubectl get pods -n deploy701 -l app=webapp
```

Expected output:

```
NAME     READY   UP-TO-DATE   AVAILABLE   AGE
webapp   3/3     3            3           15s

NAME                      READY   STATUS    RESTARTS   AGE
webapp-<hash>-<id>        1/1     Running   0          15s
webapp-<hash>-<id>        1/1     Running   0          15s
webapp-<hash>-<id>        1/1     Running   0          15s
```

**Step 3 — Inspect the Deployment**

```bash
kubectl describe deployment webapp -n deploy701
kubectl get deployment webapp -n deploy701 -o yaml | grep -A10 "strategy:"
```

Expected output (strategy section):

```yaml
strategy:
  rollingUpdate:
    maxSurge: 25%
    maxUnavailable: 25%
  type: RollingUpdate
```

**Step 4 — Expose with a Service**

```bash
kubectl expose deployment webapp \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP \
  --name=webapp-svc \
  --namespace=deploy701

kubectl get service webapp-svc -n deploy701
```

Expected output:

```
NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
webapp-svc   ClusterIP   10.96.xxx.xxx  <none>        80/TCP    5s
```

**Step 5 — Rolling update**

```bash
# Update the image (simulates a new release)
kubectl set image deployment/webapp \
  nginx=nginx:1.25-alpine \
  --namespace=deploy701

# Watch the rollout
kubectl rollout status deployment/webapp -n deploy701
```

Expected output:

```
Waiting for deployment "webapp" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "webapp" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "webapp" rollout to finish: 2 of 3 updated replicas are available...
deployment "webapp" successfully rolled out
```

**Step 6 — Rollout history**

```bash
kubectl rollout history deployment/webapp -n deploy701
```

Expected output:

```
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

```bash
# Add change-cause annotation for the next update
kubectl annotate deployment webapp -n deploy701 \
  kubernetes.io/change-cause="Update to nginx 1.25-alpine"

kubectl rollout history deployment/webapp -n deploy701
```

**Step 7 — Rollback**

```bash
# Rollback to previous revision
kubectl rollout undo deployment/webapp -n deploy701

# Verify rollback
kubectl rollout status deployment/webapp -n deploy701
kubectl get pods -n deploy701 -o jsonpath='{.items[0].spec.containers[0].image}'
```

Expected output:

```
deployment "webapp" successfully rolled out
nginx:1.24-alpine
```

**Step 8 — Manual scaling**

```bash
kubectl scale deployment webapp --replicas=5 -n deploy701
kubectl get pods -n deploy701 -l app=webapp

kubectl scale deployment webapp --replicas=2 -n deploy701
kubectl get pods -n deploy701 -l app=webapp
```

**Step 9 — Recreate strategy (for stateful scenarios)**

```bash
# Create a deployment with Recreate strategy
kubectl create deployment db-app \
  --image=redis:7-alpine \
  --replicas=2 \
  --namespace=deploy701

kubectl patch deployment db-app -n deploy701 \
  --patch '{"spec":{"strategy":{"type":"Recreate","rollingUpdate":null}}}'

kubectl get deployment db-app -n deploy701 -o jsonpath='{.spec.strategy.type}'
```

Expected output:

```
Recreate
```

**Step 10 — Deployment with resource requests and limits**

```bash
kubectl apply -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: resource-demo
  namespace: deploy701
spec:
  replicas: 2
  selector:
    matchLabels:
      app: resource-demo
  template:
    metadata:
      labels:
        app: resource-demo
    spec:
      containers:
      - name: app
        image: nginx:alpine
        resources:
          requests:
            cpu: "50m"
            memory: "64Mi"
          limits:
            cpu: "100m"
            memory: "128Mi"
EOF

kubectl get deployment resource-demo -n deploy701
kubectl describe deployment resource-demo -n deploy701 | grep -A6 "Limits:"
```

### Validation Checklist

- [ ] Can create a Deployment with a set replica count
- [ ] Can perform a rolling update with `kubectl set image` and monitor it with `kubectl rollout status`
- [ ] Can roll back to a previous revision with `kubectl rollout undo`
- [ ] Can scale a Deployment both up and down
- [ ] Understands RollingUpdate vs Recreate strategies and when to use each
- [ ] Can define resource `requests` and `limits` — critical for production scheduling
- [ ] Connects to Topic 703.2 (Kubernetes Deployments in DevOps delivery pipelines)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| Rollout stuck at 0/N | Image pull failure | Check `kubectl describe pod <pod>` for pull errors |
| `kubectl rollout undo` goes to wrong revision | No revision history | Set `--revision=1` explicitly |
| Scale to 0 breaks Service | All pods removed | Scale to at least 1 before testing Service |
| Resource limits cause OOMKilled | Limit too low for workload | Increase `memory` limit or reduce replicas |

### Cleanup

```bash
kubectl delete namespace deploy701
```

---

## Summary

| Warm-Up | Girus Lab | Key Skills Practiced | 701 Topic |
|---------|-----------|---------------------|-----------|
| WU-1 | `docker-fundamentos` | pull, run, lifecycle, tag | 702.1 |
| WU-2 | `docker-gerenciamento-containers` | exec, logs, cp, Dockerfile, resource limits | 702.1 |
| WU-3 | `docker-compose` | compose YAML, env files, health checks, scale | 702.2 |
| WU-4 | `kubernetes-fundamentos` | cluster, namespaces, pods, labels, selectors | 703.1 |
| WU-5 | `kubernetes-deployments` | deployment, rolling update, rollback, scale, strategies | 703.2 |
