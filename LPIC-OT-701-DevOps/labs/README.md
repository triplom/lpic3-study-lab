# Hands-On Labs — LPIC-OT 701 DevOps Tools Engineer

All labs run on **Kali Linux** using locally available tools. No cloud account required.

---

## Prerequisites

```bash
# Verify required tools
git --version
docker --version
docker compose version
kubectl version --client

# Install missing tools
sudo apt install -y podman kubectl helm trivy

# Install k3s (lightweight local Kubernetes)
curl -sfL https://get.k3s.io | sh -
sudo chmod 644 /etc/rancher/k3s/k3s.yaml
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
echo 'export KUBECONFIG=/etc/rancher/k3s/k3s.yaml' >> ~/.bashrc
kubectl get nodes    # Should show Ready
```

---

## Girus Warm-Up Index

Run these before the corresponding labs.

| Warm-Up | Girus Lab ID | Maps to 701 Lab |
|---------|-------------|----------------|
| [WU-1: Docker Fundamentals](girus-warmups.md#wu-1-docker-fundamentals) | `docker-fundamentos` | Lab 2 |
| [WU-2: Container Management](girus-warmups.md#wu-2-container-management) | `docker-gerenciamento-containers` | Lab 2 |
| [WU-3: Docker Compose](girus-warmups.md#wu-3-docker-compose) | `docker-compose` | Lab 3 |
| [WU-4: Kubernetes Fundamentals](girus-warmups.md#wu-4-kubernetes-fundamentals) | `kubernetes-fundamentos` | Lab 4, Lab 5 |
| [WU-5: Kubernetes Deployments](girus-warmups.md#wu-5-kubernetes-deployments) | `kubernetes-deployments` | Lab 4, Lab 5 |

```bash
girus lab start docker-fundamentos
xdg-open http://localhost:8000
```

---

## Lab 1: Git Branching, Conflicts, and Tagging

**Objective:** Practice Git branching workflow, conflict resolution, and release tagging (701.3)

**Duration:** 20–30 minutes

### Setup

```bash
mkdir -p ~/labs/lab1-git && cd ~/labs/lab1-git
git init
git config user.name "DevOps Student"
git config user.email "student@example.com"
```

### Step 1: Initial commit

```bash
echo "# My DevOps App" > README.md
echo "version=1.0" > config.txt
git add .
git commit -m "Initial commit: project structure"
```

**Expected output:**
```
[main (root-commit) abc1234] Initial commit: project structure
 2 files changed, 2 insertions(+)
 create mode 100644 README.md
 create mode 100644 config.txt
```

### Step 2: Feature branch

```bash
git checkout -b feature/add-logging
echo "log_level=info" >> config.txt
echo "log_file=/var/log/app.log" >> config.txt
git add config.txt
git commit -m "feat: add logging configuration"

echo "def log(msg):" > app.py
echo "    print(f'[LOG] {msg}')" >> app.py
git add app.py
git commit -m "feat: add logging module"
```

**Expected output:**
```
Switched to a new branch 'feature/add-logging'
[feature/add-logging def1234] feat: add logging configuration
[feature/add-logging ghi5678] feat: add logging module
```

### Step 3: Create conflict on main

```bash
git checkout main
echo "version=1.1-dev" > config.txt
echo "debug=false" >> config.txt
git add config.txt
git commit -m "fix: bump version on main"
```

### Step 4: Merge and resolve conflict

```bash
git merge feature/add-logging
```

**Expected output:**
```
Auto-merging config.txt
CONFLICT (content): Merge conflict in config.txt
Automatic merge failed; fix conflicts and then commit the result.
```

```bash
git status
```

**Expected output:**
```
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   config.txt
```

```bash
# Resolve conflict
cat > config.txt << 'EOF'
version=1.1-dev
debug=false
log_level=info
log_file=/var/log/app.log
EOF

git add config.txt
git commit -m "merge: resolve config conflict with logging feature"
git log --oneline --graph --all
```

**Expected output (`git log`):**
```
*   jkl9012 (HEAD -> main) merge: resolve config conflict with logging feature
|\
| * ghi5678 feat: add logging module
| * def1234 feat: add logging configuration
|/
* mno3456 fix: bump version on main
* abc1234 Initial commit: project structure
```

### Step 5: Release tag

```bash
git tag -a v1.1.0 -m "Release version 1.1.0 with logging support"
git tag
git show v1.1.0 | head -10
```

**Expected output (`git tag`):**
```
v1.1.0
```

### Step 6: Stash practice

```bash
echo "# TODO: add retry logic" >> app.py
git status

git stash push -m "WIP: retry logic notes"
git stash list
git status   # Should be clean

git stash pop
git status   # Changes restored
```

**Expected output (`stash list`):**
```
stash@{0}: On main: WIP: retry logic notes
```

### Step 7: Interactive rebase

```bash
git log --oneline
# Squash last 2 commits
git rebase -i HEAD~2
# In editor: change second 'pick' to 'squash', save
```

### Validation Checklist

- [ ] `git log --graph` shows a merge commit with two parents
- [ ] `git tag` shows `v1.1.0`
- [ ] `git show v1.1.0` shows annotated tag message
- [ ] `git stash list` showed the WIP entry
- [ ] `config.txt` after merge has all 4 settings

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `fatal: not a git repository` | Wrong directory | `git init` or `cd ~/labs/lab1-git` |
| `error: Your local changes would be overwritten` | Uncommitted changes | `git stash` before checkout |
| `rebase: nothing to do` | Only 1 commit in range | Use `HEAD~3` to include more commits |
| Merge conflict markers still in file | Editor not opened | Manually edit and remove `<<<`, `===`, `>>>` markers |

---

## Lab 2: Build and Push a Docker Image

> **Girus Warmup:** Run `girus lab start docker-fundamentos` before this lab.

**Objective:** Write a Dockerfile, build a multi-stage image, scan for vulnerabilities (702.3)

**Duration:** 25–35 minutes

### Setup

```bash
mkdir -p ~/labs/lab2-docker && cd ~/labs/lab2-docker
```

### Step 1: Create a Python Flask App

```bash
cat > app.py << 'EOF'
from flask import Flask, jsonify
import os

app = Flask(__name__)

@app.route('/')
def index():
    return jsonify({"message": "Hello DevOps!", "version": "1.0"})

@app.route('/health')
def health():
    return jsonify({"status": "ok"})

if __name__ == '__main__':
    port = int(os.environ.get('PORT', 5000))
    app.run(host='0.0.0.0', port=port)
EOF

cat > requirements.txt << 'EOF'
flask==3.0.0
EOF
```

### Step 2: Write the Dockerfile (Multi-Stage)

```bash
cat > Dockerfile << 'EOF'
# Stage 1: Build dependencies
FROM python:3.11-slim AS builder

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# Stage 2: Runtime image
FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PORT=5000

WORKDIR /app

COPY --from=builder /root/.local /root/.local

COPY app.py .

RUN useradd --no-create-home --shell /bin/false appuser
USER appuser

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" || exit 1

ENTRYPOINT ["python"]
CMD ["app.py"]
EOF
```

### Step 3: Create .dockerignore

```bash
cat > .dockerignore << 'EOF'
.git
__pycache__
*.pyc
*.pyo
.env
*.log
.DS_Store
EOF
```

### Step 4: Build and test

```bash
docker build -t myapp:v1.0 .
docker images myapp
```

**Expected output (`docker images`):**
```
REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
myapp        v1.0      abc123def456   30 seconds ago   195MB
```

```bash
docker run -d --name myapp -p 5000:5000 --rm myapp:v1.0
sleep 3
curl http://localhost:5000/
curl http://localhost:5000/health
```

**Expected output (`/`):**
```json
{"message": "Hello DevOps!", "version": "1.0"}
```

**Expected output (`/health`):**
```json
{"status": "ok"}
```

```bash
docker inspect --format='{{.State.Health.Status}}' myapp
docker logs myapp
docker stop myapp
```

**Expected health output (after ~30s):**
```
healthy
```

### Step 5: Vulnerability scan

```bash
trivy image myapp:v1.0
trivy image --severity HIGH,CRITICAL myapp:v1.0
```

**Expected output (excerpt):**
```
myapp:v1.0 (debian 12.x)
Total: x (HIGH: x, CRITICAL: x)
```

### Step 6: Tag for registry

```bash
docker tag myapp:v1.0 docker.io/yourusername/myapp:v1.0
docker tag myapp:v1.0 docker.io/yourusername/myapp:latest
docker images | grep myapp
```

**Expected output:**
```
myapp                          v1.0      abc123   30 min ago   195MB
docker.io/yourusername/myapp   latest    abc123   30 min ago   195MB
docker.io/yourusername/myapp   v1.0      abc123   30 min ago   195MB
```

### Validation Checklist

- [ ] `docker build` uses two stages (builder and runtime)
- [ ] Final image smaller than single-stage equivalent
- [ ] `curl /` returns JSON with `"message": "Hello DevOps!"`
- [ ] `docker inspect` shows `HEALTHCHECK` configuration
- [ ] `trivy` runs without errors (vulnerabilities may exist)
- [ ] Two tags created for the image

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `No module named 'flask'` | `--user` install not in PATH | Add `ENV PATH=/root/.local/bin:$PATH` |
| `ModuleNotFoundError` in runtime stage | Deps not copied from builder | Check `COPY --from=builder /root/.local /root/.local` |
| Health check shows `starting` for too long | Flask slow to start | Increase `--start-period` |
| `trivy: command not found` | Not installed | `apt install trivy` |

---

## Lab 3: Docker Compose Multi-Service Application

> **Girus Warmup:** Run `girus lab start docker-compose` before this lab.

**Objective:** Deploy a multi-container app with app + Redis + Nginx reverse proxy (702.2)

**Duration:** 30–40 minutes

### Setup

```bash
mkdir -p ~/labs/lab3-compose/{nginx,app}
cd ~/labs/lab3-compose
```

### Step 1: Create the App

```bash
cat > app/app.py << 'EOF'
from flask import Flask, jsonify
import redis
import os

app = Flask(__name__)
r = redis.Redis(host=os.environ.get('REDIS_HOST', 'redis'), port=6379, decode_responses=True)

@app.route('/')
def index():
    count = r.incr('visits')
    return jsonify({"message": "Hello!", "visits": count})

@app.route('/health')
def health():
    try:
        r.ping()
        return jsonify({"status": "ok", "redis": "connected"})
    except:
        return jsonify({"status": "error", "redis": "disconnected"}), 500

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
EOF

cat > app/requirements.txt << 'EOF'
flask==3.0.0
redis==5.0.1
EOF

cat > app/Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 8080
CMD ["python", "app.py"]
EOF
```

### Step 2: Nginx config

```bash
cat > nginx/default.conf << 'EOF'
upstream app {
    server app:8080;
}

server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /health {
        proxy_pass http://app/health;
    }
}
EOF
```

### Step 3: docker-compose.yml

```bash
cat > docker-compose.yml << 'EOF'
version: "3.9"

services:
  app:
    build:
      context: ./app
    environment:
      - REDIS_HOST=redis
    networks:
      - backend
      - frontend
    depends_on:
      redis:
        condition: service_healthy
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    networks:
      - backend
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    volumes:
      - redis-data:/data
    restart: unless-stopped

  nginx:
    image: nginx:1.25-alpine
    ports:
      - "8080:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    networks:
      - frontend
    depends_on:
      - app
    restart: unless-stopped

volumes:
  redis-data:

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true
EOF
```

### Step 4: Run and test

```bash
docker compose up -d --build
sleep 10
docker compose ps
```

**Expected output:**
```
NAME                     SERVICE   STATUS    PORTS
lab3-compose-app-1       app       running
lab3-compose-nginx-1     nginx     running   0.0.0.0:8080->80/tcp
lab3-compose-redis-1     redis     running   (healthy)
```

```bash
curl http://localhost:8080/
curl http://localhost:8080/
curl http://localhost:8080/health
```

**Expected output (first curl):**
```json
{"message": "Hello!", "visits": 1}
```

**Expected output (second curl):**
```json
{"message": "Hello!", "visits": 2}
```

**Expected output (health):**
```json
{"redis": "connected", "status": "ok"}
```

```bash
docker compose logs -f app --tail=20
```

### Step 5: Update service

```bash
docker compose pull redis
docker compose up -d redis
```

### Cleanup

```bash
docker compose down -v
```

**Expected output:**
```
[+] Running 5/5
 ✔ Container lab3-compose-nginx-1   Removed
 ✔ Container lab3-compose-app-1     Removed
 ✔ Container lab3-compose-redis-1   Removed
 ✔ Volume lab3-compose_redis-data   Removed
 ✔ Network lab3-compose_frontend    Removed
```

### Validation Checklist

- [ ] All 3 services show `STATUS=running`
- [ ] `visits` counter increments on each request
- [ ] `/health` shows `"redis": "connected"`
- [ ] Redis service shows `(healthy)` from healthcheck
- [ ] `backend` network marked `internal: true` (Redis not exposed)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `app` service `unhealthy` | Redis not ready yet | Increase `retries` in healthcheck |
| `Connection refused` from app to Redis | Wrong hostname | Ensure `REDIS_HOST=redis` matches service name |
| `docker compose build` fails | Missing Dockerfile | Check path in `build.context` |
| Volume not persisting | Named volume not in `volumes:` | Add `redis-data:` under top-level `volumes:` |

---

## Lab 4: Deploy with kubectl + Helm

> **Girus Warmup:** Run `girus lab start kubernetes-fundamentos` before this lab.

**Objective:** Use k3s local cluster to deploy with kubectl and Helm (703.2, 703.3)

**Duration:** 35–45 minutes

### Prerequisites

```bash
kubectl get nodes
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

**Expected output (`kubectl get nodes`):**
```
NAME          STATUS   ROLES                  AGE   VERSION
kali-laptop   Ready    control-plane,master   10m   v1.30.x+k3s1
```

### Step 1: Create namespace

```bash
kubectl create namespace lab4
kubectl config set-context --current --namespace=lab4
```

### Step 2: Deploy with kubectl

```bash
cat > deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-lab
  namespace: lab4
  labels:
    app: nginx-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-lab
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: nginx-lab
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
          resources:
            requests:
              memory: "32Mi"
              cpu: "50m"
            limits:
              memory: "64Mi"
              cpu: "100m"
EOF

cat > service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: nginx-lab-svc
  namespace: lab4
spec:
  type: NodePort
  selector:
    app: nginx-lab
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
EOF

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods -n lab4
kubectl get svc -n lab4
```

**Expected output (`get pods`):**
```
NAME                        READY   STATUS    RESTARTS   AGE
nginx-lab-xxx-aaa           1/1     Running   0          30s
nginx-lab-xxx-bbb           1/1     Running   0          30s
```

**Expected output (`get svc`):**
```
NAME            TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
nginx-lab-svc   NodePort   10.43.x.x      <none>        80:30080/TCP   20s
```

### Step 3: Rolling update and rollback

```bash
kubectl set image deployment/nginx-lab nginx=nginx:1.26 -n lab4
kubectl rollout status deployment/nginx-lab -n lab4
kubectl rollout history deployment/nginx-lab -n lab4
```

**Expected output (rollout):**
```
deployment "nginx-lab" successfully rolled out
```

**Expected output (history):**
```
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

```bash
kubectl rollout undo deployment/nginx-lab -n lab4
kubectl rollout status deployment/nginx-lab -n lab4
```

### Step 4: Scale and port forward

```bash
kubectl scale deployment nginx-lab --replicas=3 -n lab4
kubectl get pods -n lab4

kubectl port-forward svc/nginx-lab-svc 8888:80 -n lab4 &
curl http://localhost:8888/ | grep -o '<title>[^<]*</title>'
kill %1
```

**Expected output:**
```
<title>Welcome to nginx!</title>
```

### Step 5: Install with Helm

```bash
helm install my-nginx bitnami/nginx \
  --namespace lab4 \
  --set replicaCount=2 \
  --set service.type=NodePort \
  --set service.nodePorts.http=30090

helm list -n lab4
helm status my-nginx -n lab4
```

**Expected output (`helm list`):**
```
NAME       NAMESPACE  REVISION  STATUS    CHART        APP VERSION
my-nginx   lab4       1         deployed  nginx-x.x.x  1.x.x
```

```bash
helm upgrade my-nginx bitnami/nginx --namespace lab4 --set replicaCount=3
helm history my-nginx -n lab4
helm rollback my-nginx -n lab4
helm uninstall my-nginx -n lab4
```

### Cleanup

```bash
kubectl delete namespace lab4
```

### Validation Checklist

- [ ] `kubectl get pods -n lab4` shows 2 Running pods
- [ ] `kubectl rollout history` shows revision 1 and 2
- [ ] After rollback, pods run with `nginx:1.25`
- [ ] `helm list -n lab4` shows `STATUS=deployed`
- [ ] `helm history` shows upgrade and rollback revisions

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `connection refused` to kubectl | k3s not running | `sudo systemctl start k3s` |
| `KUBECONFIG` permission denied | File not readable | `sudo chmod 644 /etc/rancher/k3s/k3s.yaml` |
| `NodePort 30080 already in use` | Port conflict | Change `nodePort` to `30081` |
| `helm: chart not found` | Repo not updated | `helm repo update` |

---

## Lab 5: Full Kubernetes Workload (Deployment + Service + ConfigMap + Secret + PVC)

> **Girus Warmup:** Run `girus lab start kubernetes-deployments` before this lab.

**Objective:** Deploy a complete application stack on k3s (703.2)

**Duration:** 40–50 minutes

### Setup

```bash
mkdir -p ~/labs/lab5-k8s && cd ~/labs/lab5-k8s
kubectl create namespace lab5
```

### Step 1: ConfigMap

```bash
cat > configmap.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: lab5
data:
  APP_ENV: production
  LOG_LEVEL: info
  config.yaml: |
    server:
      port: 8080
      timeout: 30s
    cache:
      enabled: true
      ttl: 300
EOF
kubectl apply -f configmap.yaml
kubectl get configmap app-config -n lab5
```

**Expected output:**
```
NAME         DATA   AGE
app-config   3      5s
```

### Step 2: Secret

```bash
kubectl create secret generic app-secret \
  --namespace lab5 \
  --from-literal=DB_PASSWORD=supersecret123 \
  --from-literal=API_KEY=myapikey456

kubectl get secret app-secret -n lab5
kubectl get secret app-secret -n lab5 -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
echo
```

**Expected output:**
```
NAME         TYPE     DATA   AGE
app-secret   Opaque   2      5s

supersecret123
```

### Step 3: PVC

```bash
cat > pvc.yaml << 'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data-pvc
  namespace: lab5
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
EOF
kubectl apply -f pvc.yaml
kubectl get pvc -n lab5
```

**Expected output:**
```
NAME           STATUS   VOLUME                                     CAPACITY   ACCESS MODES
app-data-pvc   Bound    pvc-xxxx-xxxx-xxxx-xxxx                   1Gi        RWO
```

### Step 4: Deployment

```bash
cat > deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: lab5
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: nginx
          image: nginx:1.25-alpine
          ports:
            - containerPort: 80
          envFrom:
            - configMapRef:
                name: app-config
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secret
                  key: DB_PASSWORD
          volumeMounts:
            - name: data-volume
              mountPath: /data
            - name: config-volume
              mountPath: /etc/app-config
          resources:
            requests:
              memory: "32Mi"
              cpu: "50m"
            limits:
              memory: "128Mi"
              cpu: "200m"
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 15
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
      volumes:
        - name: data-volume
          persistentVolumeClaim:
            claimName: app-data-pvc
        - name: config-volume
          configMap:
            name: app-config
EOF
kubectl apply -f deployment.yaml
kubectl rollout status deployment/myapp -n lab5
```

**Expected output:**
```
deployment "myapp" successfully rolled out
```

### Step 5: Service and verify

```bash
cat > service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: myapp-svc
  namespace: lab5
spec:
  type: NodePort
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30085
EOF
kubectl apply -f service.yaml

kubectl get all -n lab5
kubectl get pvc,configmap,secret -n lab5
```

**Expected output (`get all` excerpt):**
```
NAME                         READY   STATUS    RESTARTS   AGE
pod/myapp-xxx-aaa            1/1     Running   0          60s
pod/myapp-xxx-bbb            1/1     Running   0          60s

NAME               TYPE       CLUSTER-IP    PORT(S)        AGE
service/myapp-svc  NodePort   10.43.x.x     80:30085/TCP   30s

NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/myapp   2/2     2            2           60s
```

### Step 6: Verify inside pods

```bash
kubectl exec -n lab5 deployment/myapp -- env | grep -E 'APP_ENV|LOG_LEVEL|DB_PASSWORD'
kubectl exec -n lab5 deployment/myapp -- ls /data
kubectl exec -n lab5 deployment/myapp -- ls /etc/app-config

kubectl port-forward -n lab5 svc/myapp-svc 8085:80 &
curl http://localhost:8085/ | grep -o '<title>[^<]*</title>'
kill %1
```

**Expected output (env):**
```
APP_ENV=production
LOG_LEVEL=info
DB_PASSWORD=supersecret123
```

**Expected output (`ls /etc/app-config`):**
```
APP_ENV
LOG_LEVEL
config.yaml
```

### Cleanup

```bash
kubectl delete namespace lab5
```

### Validation Checklist

- [ ] Both pods in `lab5` show `READY=1/1`
- [ ] `kubectl exec` shows ConfigMap and Secret env vars
- [ ] `/etc/app-config` directory contains ConfigMap keys as files
- [ ] PVC bound and `/data` directory accessible in pod
- [ ] Liveness and readiness probes configured (`kubectl describe pod`)

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| Pod `Pending` after PVC creation | k3s storage provisioner not ready | Wait 30s or check `kubectl get sc` |
| `secret not found` | Secret in wrong namespace | Ensure `--namespace lab5` on secret creation |
| Env var missing | `envFrom` misconfigured | Check `configMapRef.name` matches ConfigMap name |
| Readiness probe failing | App not responding at `/` | Check `initialDelaySeconds` is sufficient |

---

## Lab 6: Prometheus + Grafana Monitoring Stack

**Objective:** Deploy full monitoring stack, write PromQL queries, build dashboard (704.2)

**Duration:** 40–50 minutes

### Setup

```bash
mkdir -p ~/labs/lab6-monitoring && cd ~/labs/lab6-monitoring
```

### Step 1: prometheus.yml

```bash
cat > prometheus.yml << 'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alerts.yml"

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
EOF
```

### Step 2: Alert rules

```bash
cat > alerts.yml << 'EOF'
groups:
  - name: node-alerts
    rules:
      - alert: HighCPU
        expr: |
          100 - (avg by (instance) (
            rate(node_cpu_seconds_total{mode="idle"}[5m])
          ) * 100) > 80
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High CPU on {{ $labels.instance }}"

      - alert: HighMemory
        expr: |
          (node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes)
            / node_memory_MemTotal_bytes * 100 > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory on {{ $labels.instance }}"
EOF
```

### Step 3: docker-compose.yml

```bash
cat > docker-compose.yml << 'EOF'
version: "3.9"

services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./alerts.yml:/etc/prometheus/alerts.yml:ro
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=7d'
      - '--web.enable-lifecycle'

  node-exporter:
    image: prom/node-exporter:latest
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    privileged: true

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  prometheus-data:
  grafana-data:
EOF
```

### Step 4: Start and verify

```bash
docker compose up -d
sleep 15
docker compose ps
```

**Expected output:**
```
NAME                        SERVICE        STATUS    PORTS
lab6-monitoring-cadvisor-1  cadvisor       running   0.0.0.0:8080->8080/tcp
lab6-monitoring-grafana-1   grafana        running   0.0.0.0:3000->3000/tcp
lab6-monitoring-node-exporter-1  node-exporter  running  0.0.0.0:9100->9100/tcp
lab6-monitoring-prometheus-1  prometheus   running   0.0.0.0:9090->9090/tcp
```

```bash
# Verify Prometheus targets
curl -s http://localhost:9090/api/v1/targets | python3 -m json.tool | grep '"health"'
```

**Expected output:**
```
            "health": "up",
            "health": "up",
            "health": "up",
```

### Step 5: PromQL queries (at http://localhost:9090)

```promql
# Targets health
up

# CPU usage %
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage %
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100

# Disk usage %
(node_filesystem_size_bytes{fstype!="tmpfs"} - node_filesystem_free_bytes{fstype!="tmpfs"})
  / node_filesystem_size_bytes{fstype!="tmpfs"} * 100

# Network traffic (bytes/sec receive)
rate(node_network_receive_bytes_total{device="eth0"}[5m])

# Load average
node_load1

# Container CPU
rate(container_cpu_usage_seconds_total{name!=""}[5m])
```

### Step 6: Grafana dashboard (at http://localhost:3000, admin/admin)

1. Add data source → Prometheus → URL: `http://prometheus:9090`
2. Import dashboard → ID: `1860` (Node Exporter Full)
3. Custom panel: Add → Time series → Query: `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` → Title: "CPU Usage %"

### Validation Checklist

- [ ] All 4 containers show `STATUS=running`
- [ ] Prometheus targets all show `"health": "up"`
- [ ] `up` query returns 3 (prometheus, node, cadvisor)
- [ ] Node Exporter metrics available (CPU, memory, disk)
- [ ] Grafana data source connected to Prometheus

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `cadvisor` fails to start | Docker socket permissions | Add `group_add: [docker]` or run privileged |
| Prometheus target `down` | Service name DNS wrong | Use Docker service names, not localhost |
| Grafana shows "No data" | Wrong Prometheus URL | Use `http://prometheus:9090` not `localhost` |
| Alert rule syntax error | YAML indentation | Validate with `promtool check rules alerts.yml` |

### Cleanup

```bash
docker compose down -v
```

---

## Lab 7: CI/CD Pipeline Simulation

**Objective:** Build a shell-based CI/CD pipeline simulating build → test → artifact → deploy (701.4)

**Duration:** 25–35 minutes

### Setup

```bash
mkdir -p ~/labs/lab7-cicd/app && cd ~/labs/lab7-cicd
```

### Step 1: Create app and tests

```bash
cat > app/app.py << 'EOF'
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
EOF

cat > app/test_app.py << 'EOF'
import sys
import os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from app import add, subtract, multiply, divide

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
    print("  [PASS] test_add")

def test_subtract():
    assert subtract(5, 3) == 2
    print("  [PASS] test_subtract")

def test_multiply():
    assert multiply(4, 5) == 20
    print("  [PASS] test_multiply")

def test_divide():
    assert divide(10, 2) == 5.0
    print("  [PASS] test_divide")

def test_divide_by_zero():
    try:
        divide(1, 0)
        print("  [FAIL] test_divide_by_zero: expected ValueError")
        return False
    except ValueError:
        print("  [PASS] test_divide_by_zero")
    return True

if __name__ == '__main__':
    print("Running tests...")
    test_add()
    test_subtract()
    test_multiply()
    test_divide()
    test_divide_by_zero()
    print("All tests passed!")
EOF

cat > app/Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app
COPY app.py .
CMD ["python", "-c", "from app import add; print('App ready. 2+3=', add(2,3))"]
EOF
```

### Step 2: The CI/CD pipeline script

```bash
cat > pipeline.sh << 'PIPELINE'
#!/usr/bin/env bash
set -euo pipefail

APP_DIR="./app"
IMAGE_NAME="lab7-app"
VERSION="${1:-1.0.0}"
IMAGE_TAG="${IMAGE_NAME}:${VERSION}"
ARTIFACT_DIR="./artifacts"
LOG_FILE="./pipeline.log"

RED='\033[0;31m'; GREEN='\033[0;32m'; YELLOW='\033[1;33m'
BLUE='\033[0;34m'; NC='\033[0m'

log() { echo "$(date '+%Y-%m-%d %H:%M:%S') $*" | tee -a "${LOG_FILE}"; }
stage() { echo -e "\n${BLUE}══════════════════════════════════════${NC}"; echo -e "${YELLOW}  STAGE: $1${NC}"; echo -e "${BLUE}══════════════════════════════════════${NC}"; log "STAGE: $1"; }
pass() { echo -e "${GREEN}  ✓ $1${NC}"; log "PASS: $1"; }
fail() { echo -e "${RED}  ✗ $1${NC}"; log "FAIL: $1"; exit 1; }

echo "" > "${LOG_FILE}"
log "Pipeline started — version: ${VERSION}"

stage "1 / 5 — VALIDATE"
[ -f "${APP_DIR}/app.py" ]       && pass "app.py exists"       || fail "app.py not found"
[ -f "${APP_DIR}/test_app.py" ]  && pass "test_app.py exists"  || fail "test_app.py not found"
[ -f "${APP_DIR}/Dockerfile" ]   && pass "Dockerfile exists"   || fail "Dockerfile not found"
python3 -c "import py_compile; py_compile.compile('${APP_DIR}/app.py')" && pass "Python syntax OK" || fail "Syntax error in app.py"

stage "2 / 5 — TEST"
if python3 "${APP_DIR}/test_app.py"; then
    pass "All unit tests passed"
else
    fail "Tests failed"
fi

stage "3 / 5 — BUILD"
docker build -t "${IMAGE_TAG}" "${APP_DIR}" --quiet && pass "Docker image built: ${IMAGE_TAG}" || fail "Docker build failed"
docker tag "${IMAGE_TAG}" "${IMAGE_NAME}:latest" && pass "Tagged as latest"

stage "4 / 5 — SCAN"
if command -v trivy &>/dev/null; then
    CRIT=$(trivy image --severity CRITICAL --quiet --format json "${IMAGE_TAG}" 2>/dev/null | python3 -c "import sys,json; d=json.load(sys.stdin); print(sum(len(r.get('Vulnerabilities') or []) for r in d.get('Results',[])))" 2>/dev/null || echo "0")
    if [ "${CRIT}" -gt 0 ]; then
        echo -e "${YELLOW}  ⚠ ${CRIT} CRITICAL vulnerabilities found (non-blocking in this lab)${NC}"
        log "WARN: ${CRIT} critical vulnerabilities"
    else
        pass "No critical vulnerabilities found"
    fi
else
    echo "  [SKIP] trivy not installed — skipping scan"
    log "SKIP: trivy not installed"
fi

stage "5 / 5 — DEPLOY"
mkdir -p "${ARTIFACT_DIR}"
ARTIFACT="${ARTIFACT_DIR}/${IMAGE_NAME}-${VERSION}.tar"
docker save "${IMAGE_TAG}" -o "${ARTIFACT}" && pass "Artifact saved: ${ARTIFACT}"

docker rm -f "${IMAGE_NAME}-running" 2>/dev/null || true
docker run -d \
    --name "${IMAGE_NAME}-running" \
    --rm \
    "${IMAGE_TAG}" && pass "Container deployed: ${IMAGE_NAME}-running" || fail "Deployment failed"

sleep 2
if docker ps | grep -q "${IMAGE_NAME}-running"; then
    pass "Container is running"
    docker logs "${IMAGE_NAME}-running" 2>&1
else
    fail "Container failed to stay running"
fi

echo ""
echo -e "${GREEN}════════════════════════════════════════${NC}"
echo -e "${GREEN}  PIPELINE SUCCESS — version ${VERSION}${NC}"
echo -e "${GREEN}════════════════════════════════════════${NC}"
log "Pipeline completed successfully"
PIPELINE

chmod +x pipeline.sh
```

### Step 3: Run the pipeline

```bash
./pipeline.sh 1.0.0
```

**Expected output:**
```
══════════════════════════════════════
  STAGE: 1 / 5 — VALIDATE
══════════════════════════════════════
  ✓ app.py exists
  ✓ test_app.py exists
  ✓ Dockerfile exists
  ✓ Python syntax OK

══════════════════════════════════════
  STAGE: 2 / 5 — TEST
══════════════════════════════════════
Running tests...
  [PASS] test_add
  [PASS] test_subtract
  [PASS] test_multiply
  [PASS] test_divide
  [PASS] test_divide_by_zero
All tests passed!
  ✓ All unit tests passed

══════════════════════════════════════
  STAGE: 3 / 5 — BUILD
══════════════════════════════════════
  ✓ Docker image built: lab7-app:1.0.0
  ✓ Tagged as latest

══════════════════════════════════════
  STAGE: 4 / 5 — SCAN
══════════════════════════════════════
  ✓ No critical vulnerabilities found (or skipped)

══════════════════════════════════════
  STAGE: 5 / 5 — DEPLOY
══════════════════════════════════════
  ✓ Artifact saved: ./artifacts/lab7-app-1.0.0.tar
  ✓ Container deployed: lab7-app-running
  ✓ Container is running
App ready. 2+3= 5

════════════════════════════════════════
  PIPELINE SUCCESS — version 1.0.0
════════════════════════════════════════
```

### Step 4: Simulate a test failure

```bash
sed -i 's/assert add(2, 3) == 5/assert add(2, 3) == 99/' app/test_app.py
./pipeline.sh 1.2.0 || echo "Pipeline failed as expected"
```

**Expected output (stage 2):**
```
══════════════════════════════════════
  STAGE: 2 / 5 — TEST
══════════════════════════════════════
Running tests...
Traceback (most recent call last):
  ...
AssertionError
  ✗ Tests failed
Pipeline failed as expected
```

```bash
# Fix and re-run
sed -i 's/assert add(2, 3) == 99/assert add(2, 3) == 5/' app/test_app.py
./pipeline.sh 1.2.0
ls artifacts/
```

### Validation Checklist

- [ ] `./pipeline.sh 1.0.0` shows all 5 stages with green checkmarks
- [ ] `artifacts/` directory contains `.tar` file
- [ ] Test failure correctly stops pipeline at stage 2
- [ ] Fixed pipeline produces `lab7-app-1.2.0.tar` in artifacts
- [ ] `docker ps` shows `lab7-app-running` container

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `permission denied: ./pipeline.sh` | Not executable | `chmod +x pipeline.sh` |
| Stage 3 fails with `docker build` error | Dockerfile path wrong | Check `APP_DIR="./app"` and that Dockerfile is in `app/` |
| Container exits before stage 5 check | CMD exits immediately | The app prints and exits — that's expected; check logs |
| `artifacts/` not created | Script exits before reaching stage 5 | Fix earlier stage failures first |

### Cleanup

```bash
docker rm -f lab7-app-running 2>/dev/null || true
docker rmi lab7-app:1.0.0 lab7-app:1.1.0 lab7-app:1.2.0 lab7-app:latest 2>/dev/null || true
```

---

## Lab Summary

| Lab | Topic | Objectives |
|-----|-------|-----------|
| **Lab 1** | Git branching, conflicts, tags | 701.3 |
| **Lab 2** | Dockerfile, multi-stage build, scanning | 702.3, 704.1 |
| **Lab 3** | Docker Compose multi-service | 702.2 |
| **Lab 4** | kubectl + Helm on k3s | 703.2, 703.3 |
| **Lab 5** | Full K8s workload (ConfigMap/Secret/PVC) | 703.2 |
| **Lab 6** | Prometheus + Grafana monitoring stack | 704.2 |
| **Lab 7** | CI/CD pipeline simulation | 701.4 |

---

## Quick Lab Reset

```bash
# Stop all running containers
docker stop $(docker ps -q) 2>/dev/null || true

# Remove all lab containers
docker rm -f $(docker ps -aq) 2>/dev/null || true

# Clean up lab directories
rm -rf ~/labs/lab{1,2,3,4,5,6,7}-*

# Reset k3s (if needed)
kubectl delete namespace lab4 lab5 2>/dev/null || true
```

All labs run on **Kali Linux** using locally available tools. No cloud account required.

---

## Prerequisites

```bash
# Verify required tools
git --version
docker --version
docker compose version
kubectl version --client

# Install missing tools
sudo apt install -y podman kubectl helm trivy

# Install k3s (lightweight local Kubernetes)
curl -sfL https://get.k3s.io | sh -
sudo chmod 644 /etc/rancher/k3s/k3s.yaml
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
echo 'export KUBECONFIG=/etc/rancher/k3s/k3s.yaml' >> ~/.bashrc
kubectl get nodes    # Should show Ready
```

---

## Lab 1: Git Branching, Conflicts, and Tagging

**Objective:** Practice Git branching workflow, conflict resolution, and release tagging (701.3)

**Duration:** 20–30 minutes

### Setup

```bash
mkdir -p ~/labs/lab1-git && cd ~/labs/lab1-git
git init
git config user.name "DevOps Student"
git config user.email "student@example.com"
```

### Step 1: Initial Commit

```bash
echo "# My DevOps App" > README.md
echo "version=1.0" > config.txt
git add .
git commit -m "Initial commit: project structure"
```

### Step 2: Feature Branch

```bash
git checkout -b feature/add-logging
echo "log_level=info" >> config.txt
echo "log_file=/var/log/app.log" >> config.txt
git add config.txt
git commit -m "feat: add logging configuration"

echo "def log(msg):" > app.py
echo "    print(f'[LOG] {msg}')" >> app.py
git add app.py
git commit -m "feat: add logging module"
```

### Step 3: Parallel Work on Main (Create Conflict)

```bash
git checkout main
echo "version=1.1-dev" > config.txt    # Overwrites — will conflict!
echo "debug=false" >> config.txt
git add config.txt
git commit -m "fix: bump version on main"
```

### Step 4: Merge and Resolve Conflict

```bash
git merge feature/add-logging
# Expected: CONFLICT in config.txt

git status    # See conflicted file

# View conflict markers
cat config.txt

# Resolve conflict by editing config.txt:
cat > config.txt << 'EOF'
version=1.1-dev
debug=false
log_level=info
log_file=/var/log/app.log
EOF

git add config.txt
git commit -m "merge: resolve config conflict with logging feature"
git log --oneline --graph --all
```

### Step 5: Release Tag

```bash
git tag -a v1.1.0 -m "Release version 1.1.0 with logging support"
git tag                        # List tags
git show v1.1.0               # Show tag details
```

### Step 6: Stash Practice

```bash
# Start some work-in-progress
echo "# TODO: add retry logic" >> app.py
git status   # Modified

# Need to switch tasks — stash it
git stash push -m "WIP: retry logic notes"
git stash list

# Check working tree is clean
git status

# Come back to it
git stash pop
git status   # Changes restored
```

### Step 7: Interactive Rebase

```bash
git log --oneline    # See commits to squash

# Squash last 2 commits into 1
git rebase -i HEAD~2
# In editor: change second 'pick' to 'squash' (or 's')
# Save and edit the combined commit message
```

### Verification

```bash
git log --oneline --graph --all
git tag
```

---

## Lab 2: Build and Push a Docker Image

**Objective:** Write a Dockerfile, build a multi-stage image, scan for vulnerabilities (702.3)

**Duration:** 25–35 minutes

### Setup

```bash
mkdir -p ~/labs/lab2-docker && cd ~/labs/lab2-docker
```

### Step 1: Create a Python Flask App

```bash
cat > app.py << 'EOF'
from flask import Flask, jsonify
import os

app = Flask(__name__)

@app.route('/')
def index():
    return jsonify({"message": "Hello DevOps!", "version": "1.0"})

@app.route('/health')
def health():
    return jsonify({"status": "ok"})

if __name__ == '__main__':
    port = int(os.environ.get('PORT', 5000))
    app.run(host='0.0.0.0', port=port)
EOF

cat > requirements.txt << 'EOF'
flask==3.0.0
EOF
```

### Step 2: Write the Dockerfile (Multi-Stage)

```bash
cat > Dockerfile << 'EOF'
# Stage 1: Build dependencies
FROM python:3.11-slim AS builder

WORKDIR /app

# Install build deps
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Copy and install Python deps
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# Stage 2: Runtime image
FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PORT=5000

WORKDIR /app

# Copy installed packages from builder
COPY --from=builder /root/.local /root/.local

# Copy app code
COPY app.py .

# Create non-root user
RUN useradd --no-create-home --shell /bin/false appuser
USER appuser

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" || exit 1

ENTRYPOINT ["python"]
CMD ["app.py"]
EOF
```

### Step 3: Create .dockerignore

```bash
cat > .dockerignore << 'EOF'
.git
__pycache__
*.pyc
*.pyo
.env
*.log
.DS_Store
EOF
```

### Step 4: Build and Test

```bash
# Build
docker build -t myapp:v1.0 .

# Verify image size
docker images myapp

# Run
docker run -d --name myapp -p 5000:5000 --rm myapp:v1.0

# Test
sleep 3
curl http://localhost:5000/
curl http://localhost:5000/health

# Check health
docker inspect --format='{{.State.Health.Status}}' myapp

# Logs
docker logs myapp

# Stop
docker stop myapp
```

### Step 5: Scan for Vulnerabilities

```bash
trivy image myapp:v1.0
trivy image --severity HIGH,CRITICAL myapp:v1.0
```

### Step 6: Tag for Registry (No Push — Just Practice)

```bash
docker tag myapp:v1.0 docker.io/yourusername/myapp:v1.0
docker tag myapp:v1.0 docker.io/yourusername/myapp:latest
docker images | grep myapp
```

### Verification

```bash
docker history myapp:v1.0    # See layers
docker inspect myapp:v1.0 | grep -A5 Healthcheck
```

---

## Lab 3: Docker Compose Multi-Service Application

**Objective:** Deploy a multi-container app with app + Redis + Nginx reverse proxy (702.2)

**Duration:** 30–40 minutes

### Setup

```bash
mkdir -p ~/labs/lab3-compose/{nginx,app}
cd ~/labs/lab3-compose
```

### Step 1: Create the App

```bash
cat > app/app.py << 'EOF'
from flask import Flask, jsonify
import redis
import os

app = Flask(__name__)
r = redis.Redis(host=os.environ.get('REDIS_HOST', 'redis'), port=6379, decode_responses=True)

@app.route('/')
def index():
    count = r.incr('visits')
    return jsonify({"message": "Hello!", "visits": count})

@app.route('/health')
def health():
    try:
        r.ping()
        return jsonify({"status": "ok", "redis": "connected"})
    except:
        return jsonify({"status": "error", "redis": "disconnected"}), 500

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
EOF

cat > app/requirements.txt << 'EOF'
flask==3.0.0
redis==5.0.1
EOF

cat > app/Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 8080
CMD ["python", "app.py"]
EOF
```

### Step 2: Nginx Config

```bash
cat > nginx/default.conf << 'EOF'
upstream app {
    server app:8080;
}

server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /health {
        proxy_pass http://app/health;
    }
}
EOF
```

### Step 3: docker-compose.yml

```bash
cat > docker-compose.yml << 'EOF'
version: "3.9"

services:
  app:
    build:
      context: ./app
    environment:
      - REDIS_HOST=redis
    networks:
      - backend
      - frontend
    depends_on:
      redis:
        condition: service_healthy
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    networks:
      - backend
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    volumes:
      - redis-data:/data
    restart: unless-stopped

  nginx:
    image: nginx:1.25-alpine
    ports:
      - "8080:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    networks:
      - frontend
    depends_on:
      - app
    restart: unless-stopped

volumes:
  redis-data:

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true    # Redis not reachable from outside
EOF
```

### Step 4: Run and Test

```bash
docker compose up -d --build

# Check status
docker compose ps

# Test via Nginx
curl http://localhost:8080/
curl http://localhost:8080/
curl http://localhost:8080/health

# View logs
docker compose logs -f app

# Scale app (if not using Nginx upstream)
# docker compose up -d --scale app=2

# Update: pull new image for a service
docker compose pull redis
docker compose up -d redis

# Cleanup
docker compose down -v
```

---

## Lab 4: Deploy with kubectl + Helm

**Objective:** Use k3s local cluster to deploy with kubectl and Helm (703.2, 703.3)

**Duration:** 35–45 minutes

### Prerequisites

```bash
# k3s must be running
kubectl get nodes    # Should show 1 Ready node
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

### Step 1: Create a Namespace

```bash
kubectl create namespace lab4
kubectl config set-context --current --namespace=lab4
```

### Step 2: Deploy with kubectl

```bash
# Create deployment manifest
cat > deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-lab
  namespace: lab4
  labels:
    app: nginx-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-lab
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: nginx-lab
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
          resources:
            requests:
              memory: "32Mi"
              cpu: "50m"
            limits:
              memory: "64Mi"
              cpu: "100m"
EOF

cat > service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: nginx-lab-svc
  namespace: lab4
spec:
  type: NodePort
  selector:
    app: nginx-lab
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
EOF

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# Verify
kubectl get pods -n lab4
kubectl get svc -n lab4
kubectl describe deployment nginx-lab -n lab4
```

### Step 3: Rolling Update and Rollback

```bash
# Update image
kubectl set image deployment/nginx-lab nginx=nginx:1.26 -n lab4

# Watch rollout
kubectl rollout status deployment/nginx-lab -n lab4

# Check history
kubectl rollout history deployment/nginx-lab -n lab4

# Rollback
kubectl rollout undo deployment/nginx-lab -n lab4
kubectl rollout status deployment/nginx-lab -n lab4
```

### Step 4: Scale and Port Forward

```bash
kubectl scale deployment nginx-lab --replicas=3 -n lab4
kubectl get pods -n lab4

# Access via port forward
kubectl port-forward svc/nginx-lab-svc 8888:80 -n lab4 &
curl http://localhost:8888/
kill %1
```

### Step 5: Install with Helm

```bash
# Install nginx via Helm
helm install my-nginx bitnami/nginx \
  --namespace lab4 \
  --set replicaCount=2 \
  --set service.type=NodePort \
  --set service.nodePorts.http=30090

# List releases
helm list -n lab4

# Status
helm status my-nginx -n lab4

# Get values used
helm get values my-nginx -n lab4

# Upgrade
helm upgrade my-nginx bitnami/nginx \
  --namespace lab4 \
  --set replicaCount=3

# History
helm history my-nginx -n lab4

# Rollback
helm rollback my-nginx -n lab4

# Uninstall
helm uninstall my-nginx -n lab4
```

### Cleanup

```bash
kubectl delete namespace lab4
```

---

## Lab 5: Full Kubernetes Workload (Deployment + Service + ConfigMap + Secret + PVC)

**Objective:** Deploy a complete application stack on k3s (703.2)

**Duration:** 40–50 minutes

### Setup

```bash
mkdir -p ~/labs/lab5-k8s && cd ~/labs/lab5-k8s
kubectl create namespace lab5
```

### Step 1: ConfigMap

```bash
cat > configmap.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: lab5
data:
  APP_ENV: production
  LOG_LEVEL: info
  config.yaml: |
    server:
      port: 8080
      timeout: 30s
    cache:
      enabled: true
      ttl: 300
EOF
kubectl apply -f configmap.yaml
```

### Step 2: Secret

```bash
kubectl create secret generic app-secret \
  --namespace lab5 \
  --from-literal=DB_PASSWORD=supersecret123 \
  --from-literal=API_KEY=myapikey456

kubectl get secret app-secret -n lab5
kubectl get secret app-secret -n lab5 -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
echo
```

### Step 3: PersistentVolumeClaim

```bash
cat > pvc.yaml << 'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data-pvc
  namespace: lab5
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
EOF
kubectl apply -f pvc.yaml
kubectl get pvc -n lab5
```

### Step 4: Deployment

```bash
cat > deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: lab5
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: nginx
          image: nginx:1.25-alpine
          ports:
            - containerPort: 80
          envFrom:
            - configMapRef:
                name: app-config
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: app-secret
                  key: DB_PASSWORD
          volumeMounts:
            - name: data-volume
              mountPath: /data
            - name: config-volume
              mountPath: /etc/app-config
          resources:
            requests:
              memory: "32Mi"
              cpu: "50m"
            limits:
              memory: "128Mi"
              cpu: "200m"
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 15
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
      volumes:
        - name: data-volume
          persistentVolumeClaim:
            claimName: app-data-pvc
        - name: config-volume
          configMap:
            name: app-config
EOF
kubectl apply -f deployment.yaml
```

### Step 5: Service

```bash
cat > service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: myapp-svc
  namespace: lab5
spec:
  type: NodePort
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30085
EOF
kubectl apply -f service.yaml
```

### Step 6: Verify Everything

```bash
kubectl get all -n lab5
kubectl get pvc,configmap,secret -n lab5

# Verify pods have env vars
kubectl exec -n lab5 deployment/myapp -- env | grep -E 'APP_ENV|LOG_LEVEL|DB_PASSWORD'

# Verify volume is mounted
kubectl exec -n lab5 deployment/myapp -- ls /data
kubectl exec -n lab5 deployment/myapp -- ls /etc/app-config

# Access app
kubectl port-forward -n lab5 svc/myapp-svc 8085:80 &
curl http://localhost:8085/
kill %1
```

### Cleanup

```bash
kubectl delete namespace lab5
```

---

## Lab 6: Prometheus + Grafana Monitoring Stack

**Objective:** Deploy full monitoring stack, write PromQL queries, build dashboard (704.2)

**Duration:** 40–50 minutes

### Setup

```bash
mkdir -p ~/labs/lab6-monitoring && cd ~/labs/lab6-monitoring
```

### Step 1: prometheus.yml

```bash
cat > prometheus.yml << 'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alerts.yml"

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
EOF
```

### Step 2: Alert Rules

```bash
cat > alerts.yml << 'EOF'
groups:
  - name: node-alerts
    rules:
      - alert: HighCPU
        expr: |
          100 - (avg by (instance) (
            rate(node_cpu_seconds_total{mode="idle"}[5m])
          ) * 100) > 80
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High CPU on {{ $labels.instance }}"

      - alert: HighMemory
        expr: |
          (node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes)
            / node_memory_MemTotal_bytes * 100 > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory on {{ $labels.instance }}"
EOF
```

### Step 3: docker-compose.yml

```bash
cat > docker-compose.yml << 'EOF'
version: "3.9"

services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./alerts.yml:/etc/prometheus/alerts.yml:ro
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=7d'
      - '--web.enable-lifecycle'

  node-exporter:
    image: prom/node-exporter:latest
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    privileged: true

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  prometheus-data:
  grafana-data:
EOF
```

### Step 4: Start the Stack

```bash
docker compose up -d
sleep 15
docker compose ps
```

### Step 5: Explore Prometheus (http://localhost:9090)

Try these PromQL queries in the Prometheus UI:

```promql
# Targets health
up

# CPU usage %
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage %
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100

# Disk usage %
(node_filesystem_size_bytes{fstype!="tmpfs"} - node_filesystem_free_bytes{fstype!="tmpfs"})
  / node_filesystem_size_bytes{fstype!="tmpfs"} * 100

# Network traffic (bytes/sec receive)
rate(node_network_receive_bytes_total{device="eth0"}[5m])

# Load average
node_load1

# Container CPU
rate(container_cpu_usage_seconds_total{name!=""}[5m])
```

### Step 6: Grafana Dashboard (http://localhost:3000, admin/admin)

1. Add data source → Prometheus → URL: `http://prometheus:9090`
2. Import dashboard → ID: `1860` (Node Exporter Full)
3. Create a custom panel:
   - Add panel → Time series
   - Query: `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`
   - Title: "CPU Usage %"
   - Unit: Percent (0-100)

### Cleanup

```bash
docker compose down -v
```

---

## Lab 7: CI/CD Pipeline Simulation

**Objective:** Build a shell-based CI/CD pipeline simulating build → test → artifact → deploy (701.4)

**Duration:** 25–35 minutes

### Setup

```bash
mkdir -p ~/labs/lab7-cicd/app && cd ~/labs/lab7-cicd
```

### Step 1: Create a Simple App with Tests

```bash
cat > app/app.py << 'EOF'
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
EOF

cat > app/test_app.py << 'EOF'
import sys
import os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from app import add, subtract, multiply, divide

def test_add():
    assert add(2, 3) == 5
    assert add(-1, 1) == 0
    print("  [PASS] test_add")

def test_subtract():
    assert subtract(5, 3) == 2
    print("  [PASS] test_subtract")

def test_multiply():
    assert multiply(4, 5) == 20
    print("  [PASS] test_multiply")

def test_divide():
    assert divide(10, 2) == 5.0
    print("  [PASS] test_divide")

def test_divide_by_zero():
    try:
        divide(1, 0)
        print("  [FAIL] test_divide_by_zero: expected ValueError")
        return False
    except ValueError:
        print("  [PASS] test_divide_by_zero")
    return True

if __name__ == '__main__':
    print("Running tests...")
    test_add()
    test_subtract()
    test_multiply()
    test_divide()
    test_divide_by_zero()
    print("All tests passed!")
EOF

cat > app/Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app
COPY app.py .
CMD ["python", "-c", "from app import add; print('App ready. 2+3=', add(2,3))"]
EOF
```

### Step 2: The CI/CD Pipeline Script

```bash
cat > pipeline.sh << 'PIPELINE'
#!/usr/bin/env bash
set -euo pipefail

# ============================================================
# CI/CD Pipeline — LPI 701 DevOps Lab 7
# Stages: validate → test → build → scan → deploy
# ============================================================

APP_DIR="./app"
IMAGE_NAME="lab7-app"
VERSION="${1:-1.0.0}"
IMAGE_TAG="${IMAGE_NAME}:${VERSION}"
ARTIFACT_DIR="./artifacts"
LOG_FILE="./pipeline.log"

# Colors
RED='\033[0;31m'; GREEN='\033[0;32m'; YELLOW='\033[1;33m'
BLUE='\033[0;34m'; NC='\033[0m'

log() { echo "$(date '+%Y-%m-%d %H:%M:%S') $*" | tee -a "${LOG_FILE}"; }
stage() { echo -e "\n${BLUE}══════════════════════════════════════${NC}"; echo -e "${YELLOW}  STAGE: $1${NC}"; echo -e "${BLUE}══════════════════════════════════════${NC}"; log "STAGE: $1"; }
pass() { echo -e "${GREEN}  ✓ $1${NC}"; log "PASS: $1"; }
fail() { echo -e "${RED}  ✗ $1${NC}"; log "FAIL: $1"; exit 1; }

echo "" > "${LOG_FILE}"
log "Pipeline started — version: ${VERSION}"

# ─────────────────────────────────────────
stage "1 / 5 — VALIDATE"
# ─────────────────────────────────────────

[ -f "${APP_DIR}/app.py" ]       && pass "app.py exists"       || fail "app.py not found"
[ -f "${APP_DIR}/test_app.py" ]  && pass "test_app.py exists"  || fail "test_app.py not found"
[ -f "${APP_DIR}/Dockerfile" ]   && pass "Dockerfile exists"   || fail "Dockerfile not found"
python3 -c "import py_compile; py_compile.compile('${APP_DIR}/app.py')" && pass "Python syntax OK" || fail "Syntax error in app.py"

# ─────────────────────────────────────────
stage "2 / 5 — TEST"
# ─────────────────────────────────────────

if python3 "${APP_DIR}/test_app.py"; then
    pass "All unit tests passed"
else
    fail "Tests failed"
fi

# ─────────────────────────────────────────
stage "3 / 5 — BUILD"
# ─────────────────────────────────────────

docker build -t "${IMAGE_TAG}" "${APP_DIR}" --quiet && pass "Docker image built: ${IMAGE_TAG}" || fail "Docker build failed"
docker tag "${IMAGE_TAG}" "${IMAGE_NAME}:latest" && pass "Tagged as latest"

# ─────────────────────────────────────────
stage "4 / 5 — SCAN"
# ─────────────────────────────────────────

if command -v trivy &>/dev/null; then
    CRIT=$(trivy image --severity CRITICAL --quiet --format json "${IMAGE_TAG}" 2>/dev/null | python3 -c "import sys,json; d=json.load(sys.stdin); print(sum(len(r.get('Vulnerabilities') or []) for r in d.get('Results',[])))" 2>/dev/null || echo "0")
    if [ "${CRIT}" -gt 0 ]; then
        echo -e "${YELLOW}  ⚠ ${CRIT} CRITICAL vulnerabilities found (non-blocking in this lab)${NC}"
        log "WARN: ${CRIT} critical vulnerabilities"
    else
        pass "No critical vulnerabilities found"
    fi
else
    echo "  [SKIP] trivy not installed — skipping scan"
    log "SKIP: trivy not installed"
fi

# ─────────────────────────────────────────
stage "5 / 5 — DEPLOY"
# ─────────────────────────────────────────

# Create artifact (simulating artifact storage)
mkdir -p "${ARTIFACT_DIR}"
ARTIFACT="${ARTIFACT_DIR}/${IMAGE_NAME}-${VERSION}.tar"
docker save "${IMAGE_TAG}" -o "${ARTIFACT}" && pass "Artifact saved: ${ARTIFACT}"

# Deploy (simulate: stop old, start new)
docker rm -f "${IMAGE_NAME}-running" 2>/dev/null || true
docker run -d \
    --name "${IMAGE_NAME}-running" \
    --rm \
    "${IMAGE_TAG}" && pass "Container deployed: ${IMAGE_NAME}-running" || fail "Deployment failed"

sleep 2
if docker ps | grep -q "${IMAGE_NAME}-running"; then
    pass "Container is running"
    docker logs "${IMAGE_NAME}-running" 2>&1
else
    fail "Container failed to stay running"
fi

# ─────────────────────────────────────────
echo ""
echo -e "${GREEN}════════════════════════════════════════${NC}"
echo -e "${GREEN}  PIPELINE SUCCESS — version ${VERSION}${NC}"
echo -e "${GREEN}════════════════════════════════════════${NC}"
log "Pipeline completed successfully"
PIPELINE

chmod +x pipeline.sh
```

### Step 3: Run the Pipeline

```bash
./pipeline.sh 1.0.0

# Simulate a version bump
./pipeline.sh 1.1.0

# Check artifacts
ls artifacts/

# Check running container
docker ps | grep lab7
```

### Step 4: Simulate a Test Failure

```bash
# Break a test temporarily
sed -i 's/assert add(2, 3) == 5/assert add(2, 3) == 99/' app/test_app.py
./pipeline.sh 1.2.0 || echo "Pipeline failed as expected"

# Fix it
sed -i 's/assert add(2, 3) == 99/assert add(2, 3) == 5/' app/test_app.py
./pipeline.sh 1.2.0
```

### Cleanup

```bash
docker rm -f lab7-app-running 2>/dev/null || true
docker rmi lab7-app:1.0.0 lab7-app:1.1.0 lab7-app:1.2.0 lab7-app:latest 2>/dev/null || true
```

---

## Lab Summary

| Lab | Topic | Objectives |
|-----|-------|-----------|
| **Lab 1** | Git branching, conflicts, tags | 701.3 |
| **Lab 2** | Dockerfile, multi-stage build, scanning | 702.3, 704.1 |
| **Lab 3** | Docker Compose multi-service | 702.2 |
| **Lab 4** | kubectl + Helm on k3s | 703.2, 703.3 |
| **Lab 5** | Full K8s workload (ConfigMap/Secret/PVC) | 703.2 |
| **Lab 6** | Prometheus + Grafana monitoring stack | 704.2 |
| **Lab 7** | CI/CD pipeline simulation | 701.4 |

---

## Quick Lab Reset

```bash
# Stop all running containers
docker stop $(docker ps -q) 2>/dev/null || true

# Remove all lab containers
docker rm -f $(docker ps -aq) 2>/dev/null || true

# Clean up lab directories
rm -rf ~/labs/lab{1,2,3,4,5,6,7}-*

# Reset k3s (if needed)
kubectl delete namespace lab4 lab5 2>/dev/null || true
```
