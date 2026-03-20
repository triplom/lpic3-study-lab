# Exam Tips & Quick Reference — LPI 701-200

**LPI DevOps Tools Engineer | LPIC-OT Track**

---

## Exam Facts

| Item | Detail |
|------|--------|
| Exam code | 701-200 |
| Questions | ~60 |
| Duration | 90 minutes |
| Passing score | ~500/800 |
| Cost | ~USD $200 |
| Format | Multiple choice + fill-in-the-blank |
| Validity | 5 years |
| Languages | English, Japanese |
| Version | 2.0 |

---

## Topic Weights (Study Priority)

| Topic | Subject | Weight | Priority |
|-------|---------|--------|----------|
| **703.2** | Basic Kubernetes Operations | **7** | Highest |
| **701.1** | Modern Software Development | 6 | High |
| **701.3** | Source Code Management (Git) | 6 | High |
| **704.2** | Prometheus Monitoring | 6 | High |
| **702.1** | Container Management | 5 | High |
| **702.3** | Container Image Building | 5 | High |
| **701.2** | Standard Components and Platforms | 3 | Medium |
| **701.4** | CI/CD | 3 | Medium |
| **702.2** | Docker Compose Orchestration | 3 | Medium |
| **703.1** | Kubernetes Architecture | 4 | Medium |
| **704.1** | Cloud Native Security | 4 | Medium |
| **705.3** | Kubernetes Package Management | 2 | Lower |
| **701.5** | Software Composition/Licensing | 2 | Lower |
| **704.3** | Log Management | 2 | Lower |
| **704.4** | Tracing | 2 | Lower |
| **TOTAL** | | **60** | |

---

## High-Frequency Commands (Memorize These)

### Git
```bash
git init | clone | add | commit | push | pull | fetch
git branch | checkout -b | merge | rebase
git stash | stash pop | stash list
git log --oneline --graph | diff | status
git tag -a v1.0 -m "msg" | push --tags
git revert HEAD | reset --soft HEAD~1
git remote add | remote -v | push -u origin main
```

### Docker
```bash
docker run -d --name web -p 8080:80 nginx
docker run -it --rm ubuntu bash
docker ps -a | rm -f | stop | start | restart
docker exec -it web bash | logs -f web
docker build -t myapp:v1 .
docker push myrepo/myapp:v1 | pull nginx:1.25
docker inspect web | stats | top web
docker network create | connect | ls
docker volume create | ls | rm | prune
```

### kubectl
```bash
kubectl apply -f manifest.yaml
kubectl get pods/svc/deploy/all -n myapp
kubectl describe pod mypod
kubectl logs -f mypod | exec -it mypod -- bash
kubectl scale deployment myapp --replicas=5
kubectl set image deployment/myapp app=nginx:1.26
kubectl rollout status/undo/history deployment/myapp
kubectl port-forward svc/mysvc 8080:80
kubectl create secret generic | configmap | namespace
kubectl top nodes | pods
```

---

## Common Exam Traps

### Git
- `git pull` = `git fetch` + `git merge` (NOT `git fetch` + `git rebase`)
- `git reset --hard` discards changes permanently
- `git revert` creates a NEW commit (safe for shared branches)
- `git rebase` rewrites history (NEVER on shared/public branches)
- Annotated tags (`-a`) store tagger, date, message; lightweight tags don't
- `git stash` does NOT stash untracked files unless `--include-untracked`

### Docker
- `CMD` can be overridden at `docker run` time; `ENTRYPOINT` requires `--entrypoint`
- Shell form (`CMD nginx`) runs via `/bin/sh -c` — signals don't reach process!
- Always use **exec form** `CMD ["nginx"]` for proper signal handling
- `COPY` does NOT auto-extract archives; `ADD` does (but prefer `COPY`)
- `docker rm` removes containers; `docker rmi` removes images
- Default bridge network does NOT support DNS; user-defined networks do
- Named volumes are managed by Docker; bind mounts are host-controlled
- `.dockerignore` must be in the build context directory

### Kubernetes
- `kubectl apply` is idempotent; `kubectl create` fails if resource exists
- Pod **labels** are used for Service selector matching (not annotations)
- `kubectl delete namespace myapp` deletes ALL resources in that namespace!
- ClusterIP is default Service type (not accessible from outside cluster)
- Secrets values in YAML must be **base64 encoded** in `data:` field; use `stringData:` for plain text
- `kubectl drain` evicts pods; `kubectl cordon` only prevents NEW scheduling
- PVC **Access Modes** must match PV access modes
- `requests` = guaranteed minimum (scheduler uses this); `limits` = maximum allowed
- Container `port: containerPort` is documentation only — it doesn't actually expose ports
- `kubectl rollout undo` rolls back to PREVIOUS revision, not necessarily v1

### Prometheus
- Prometheus uses **pull** model (scrapes targets); only Pushgateway accepts pushes
- `rate()` requires a **range vector** (e.g., `[5m]`) — always in square brackets
- Counter values can only go up; use `rate()` or `increase()` to get meaningful values
- `histogram_quantile(0.95, ...)` takes the **bucket** metric with `le` label
- Alert `for:` duration means condition must be true for that long before firing
- `evaluation_interval` controls how often alerting/recording rules are evaluated
- `scrape_interval` controls how often targets are scraped for metrics

### Security / Misc
- CVSS score 9.0–10.0 = Critical; 7.0–8.9 = High
- OAuth 2.0 = **authorization** (not authentication); OIDC adds authentication
- TOTP changes every **30 seconds** (not 60)
- bcrypt, scrypt, Argon2 = password hashing (slow by design); SHA-256 is NOT suitable for passwords
- TLS 1.0 and 1.1 are deprecated; use TLS 1.2 or 1.3
- SPDX = Linux Foundation SBOM standard; CycloneDX = OWASP SBOM standard

---

## Key Configuration Files

| File | Tool | Purpose |
|------|------|---------|
| `~/.gitconfig` | Git | Global user config |
| `.gitignore` | Git | Ignored files |
| `.gitattributes` | Git | File attributes |
| `~/.docker/config.json` | Docker | Registry credentials |
| `Dockerfile` | Docker | Image build instructions |
| `.dockerignore` | Docker | Build context exclusions |
| `docker-compose.yml` | Compose | Multi-container app definition |
| `~/.kube/config` | kubectl | Kubernetes cluster credentials |
| `/etc/rancher/k3s/k3s.yaml` | k3s | k3s kubeconfig |
| `prometheus.yml` | Prometheus | Scrape + alert config |
| `alertmanager.yml` | Alertmanager | Notification routing |
| `Chart.yaml` | Helm | Chart metadata |
| `values.yaml` | Helm | Default chart values |

---

## Key Ports

| Service | Port |
|---------|------|
| Kubernetes API | 6443 |
| etcd client | 2379 |
| etcd peer | 2380 |
| kubelet | 10250 |
| kube-proxy | 10256 |
| NodePort range | 30000-32767 |
| Prometheus | 9090 |
| Alertmanager | 9093 |
| Pushgateway | 9091 |
| Node Exporter | 9100 |
| Blackbox Exporter | 9115 |
| Grafana | 3000 |
| Jaeger UI | 16686 |
| OTLP gRPC | 4317 |
| OTLP HTTP | 4318 |
| Docker registry | 5000 (default) |

---

## Dockerfile Instruction Order (Optimal Cache)

```dockerfile
FROM base-image          # 1. Base image
ARG / ENV                # 2. Variables
LABEL / EXPOSE / SHELL   # 3. Metadata (rarely changes)
RUN apt-get update ...   # 4. OS deps (changes infrequently)
COPY package*.json ./    # 5. Dependency manifest
RUN npm install          # 6. App deps (changes when package.json changes)
COPY . .                 # 7. Source code (changes most often)
USER                     # 8. Non-root user
HEALTHCHECK              # 9. Health check
ENTRYPOINT / CMD         # 10. Start command
```

---

## Software Licenses Quick Reference

| License | Type | Can use in proprietary? |
|---------|------|------------------------|
| MIT | Permissive | Yes |
| Apache 2.0 | Permissive | Yes |
| BSD 2/3-clause | Permissive | Yes |
| LGPL | Weak copyleft | Yes (link only) |
| GPL v2/v3 | Strong copyleft | No |
| AGPL | Network copyleft | No |
| Proprietary | Proprietary | Depends on license |

---

## CVSS Score Ranges

| Score | Severity |
|-------|----------|
| 0.0 | None |
| 0.1–3.9 | Low |
| 4.0–6.9 | Medium |
| 7.0–8.9 | High |
| 9.0–10.0 | Critical |

---

## Git Workflow Cheat

| Workflow | Branches | Merge Strategy |
|----------|---------|---------------|
| Feature Branch | main + feature/* | PR → merge |
| Gitflow | main, develop, feature/*, release/*, hotfix/* | Merge commits |
| Trunk-Based | main + short-lived feature/* | PR → squash merge |
| Forking | upstream/main + fork/feature/* | PR to upstream |

---

## PromQL Rate vs irate vs increase

| Function | Use When | Window |
|----------|---------|--------|
| `rate(x[t])` | Dashboards, alerts, slow changes | ≥ 4× scrape interval |
| `irate(x[t])` | Spiky metrics, real-time view | ≥ 2 data points |
| `increase(x[t])` | Total count over period | Any range |

---

## Kubernetes Object Relationships

```
Deployment
  └── ReplicaSet
        └── Pod(s)
              └── Container(s)

Service  →  Pod(s)  [via label selector]
Ingress  →  Service →  Pod(s)

PersistentVolumeClaim → PersistentVolume → Storage

ConfigMap/Secret  →  Pod(s)  [env vars or volumes]
```

---

## Fill-in-the-Blank Likely Commands

```bash
# Git
git config --global user.email "..."
git checkout -b feature/name
git rebase -i HEAD~3
git stash --include-untracked

# Docker
docker run -d --name web -p 8080:80 --restart always nginx
docker build --no-cache -t myapp:latest .
docker compose up -d --build

# kubectl
kubectl apply -f deployment.yaml
kubectl rollout undo deployment/myapp
kubectl scale deployment myapp --replicas=3
kubectl port-forward svc/myapp 8080:80

# Helm
helm repo add bitnami https://charts.bitnami.com/bitnami
helm upgrade --install myrelease bitnami/nginx -f values.yaml

# Prometheus
rate(http_requests_total[5m])
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
```

---

## Last-Minute Study Priority

**Day before exam:**
1. Review all kubectl commands (weight 7 is highest single objective)
2. Practice PromQL: `rate()`, `sum by()`, `histogram_quantile()`
3. Review Docker `run` flags and `build` flags
4. Know Git merge vs rebase, and when to use each
5. Review Dockerfile instruction order and CMD vs ENTRYPOINT
6. Know Service types: ClusterIP, NodePort, LoadBalancer
7. Know the difference: ConfigMap (non-sensitive) vs Secret (sensitive)
