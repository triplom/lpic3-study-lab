# Practice Tests & Self-Assessment

**LPI 701-200 DevOps Tools Engineer**

---

## Self-Assessment: 701 — Software Engineering

### 701.1 Modern Software Development

1. What is the difference between microservices and monolithic architecture?
2. What does "immutable infrastructure" mean? Give an example.
3. Explain the 12-Factor App methodology — name at least 5 factors.
4. What is "infrastructure as code"? Name two tools that implement it.
5. What is the difference between horizontal scaling and vertical scaling?
6. What is blue-green deployment? How does it minimize downtime?
7. Define canary deployment. When would you use it over blue-green?
8. What does SOLID stand for? Briefly explain each principle.
9. What is the difference between REST and GraphQL APIs?
10. What is loose coupling in software architecture? Why is it important in DevOps?

### 701.2 Standard Components and Platforms

1. What is a message queue? Give two examples of message queue systems.
2. What is the difference between synchronous and asynchronous communication between services?
3. What is a reverse proxy? How does Nginx serve as one?
4. What are the main differences between SQL and NoSQL databases?
5. Name three cloud-native services typically used as "platform components."
6. What is service discovery in a microservices context?
7. What is a service mesh? Name one implementation.

### 701.3 Source Code Management (Git)

1. What is the difference between `git merge` and `git rebase`?
2. When should you NOT use `git rebase`? Why?
3. What command shows the commit graph across all branches in one line per commit?
4. How do you create an annotated tag and push it to origin?
5. What is the difference between `git fetch` and `git pull`?
6. How do you undo the last commit while keeping changes in the working directory?
7. What does `git stash --include-untracked` do that plain `git stash` does not?
8. How do you resolve a merge conflict after `git merge` fails?
9. What is a submodule in Git? When would you use one?
10. What is the purpose of `.gitattributes`?

**Answers:**
1. Merge preserves history and adds merge commit; rebase rewrites commits onto a new base for linear history
2. Never on shared/public branches — rewrites commit history causing conflicts for others
3. `git log --oneline --graph --all`
4. `git tag -a v1.0.0 -m "Release 1.0"` then `git push origin v1.0.0`
5. `fetch` downloads but doesn't integrate; `pull` = fetch + merge
6. `git reset --soft HEAD~1` (or `--mixed` to also unstage)
7. Also stashes untracked files (new files not yet added to index)
8. Edit the conflict markers, `git add <files>`, `git commit`
9. A repo inside another repo; use when depending on external project at a specific version
10. Defines per-file attributes: line endings (CRLF/LF), diff drivers, merge strategies

### 701.4 CI/CD

1. What is the difference between Continuous Integration, Continuous Delivery, and Continuous Deployment?
2. Name the typical stages in a CI/CD pipeline.
3. What is a pipeline artifact? Give an example.
4. What is a "green build"? Why is it important?
5. What is the purpose of a staging environment in a CD pipeline?

### 701.5 Licensing

1. What is the key difference between GPL and MIT licenses?
2. Can you include MIT-licensed code in a proprietary product? Can you include GPL-licensed code?
3. What is AGPL and how does it close the "SaaS loophole"?
4. What does SPDX stand for and who maintains it?
5. What is the difference between SPDX and CycloneDX?

---

## Self-Assessment: 702 — Application Container

### 702.1 Container Management

1. What Linux kernel features enable container isolation? Name at least 3.
2. What is the difference between Docker and Podman architectures?
3. What command runs an nginx container detached, named "web", mapping port 8080 to 80?
4. What is a user-defined Docker network? How does it differ from the default bridge?
5. What is the difference between a named volume and a bind mount?
6. What flag do you add to `docker run` to automatically remove the container when it exits?
7. How do you copy a file from a running container to the host?
8. What does `docker stats` show? What about `docker top`?
9. What is rootless container mode? Which tool supports it natively without configuration?
10. What Docker CLI command scans an image for known CVEs?

**Answers:**
1. Namespaces (PID, NET, MNT, UTS, IPC, USER), cgroups, union filesystems (overlay2), seccomp, capabilities
2. Docker requires `dockerd` daemon (root); Podman is daemonless, rootless by default
3. `docker run -d --name web -p 8080:80 nginx`
4. User-defined networks include embedded DNS — containers can reach each other by name; default bridge does not
5. Named volume: managed by Docker, in Docker's storage area; bind mount: specific host path
6. `--rm`
7. `docker cp web:/path/on/container ./local/path`
8. `stats`: live CPU/memory/net/disk usage; `top`: processes running in container
9. Rootless mode runs containers without root on the host; Podman supports it natively
10. `docker scout cves <image>` (or use `trivy image <image>`)

### 702.2 Docker Compose

1. What is the default filename Docker Compose looks for?
2. What does `depends_on` do in a Compose service definition?
3. How do you view logs from the "db" service only?
4. What command stops and removes containers AND volumes?
5. How do you scale the "web" service to 3 instances using Compose?
6. What is the purpose of `healthcheck` in a Compose service?
7. How do environment variables in a `.env` file relate to Compose?

### 702.3 Image Building

1. What is the difference between `COPY` and `ADD` in a Dockerfile?
2. What is the difference between `CMD` and `ENTRYPOINT`?
3. Why should you use exec form `["nginx"]` instead of shell form `nginx` for CMD/ENTRYPOINT?
4. What is a multi-stage build and why is it useful?
5. Why should you combine multiple `RUN` instructions into one when installing packages?
6. What is the correct order of Dockerfile instructions to maximize layer caching for a Node.js app?
7. What does `.dockerignore` do and why is it important?
8. How do you pass a build-time variable to a Dockerfile?
9. What command builds with no cache?
10. What is the purpose of `EXPOSE` in a Dockerfile?

**Answers:**
1. `COPY` only copies files; `ADD` also auto-extracts archives and can download URLs
2. `CMD` provides default arguments; `ENTRYPOINT` sets the main executable; together, CMD = default args to ENTRYPOINT
3. Shell form runs via `/bin/sh -c`; signals (SIGTERM) go to the shell, not the process — container won't stop gracefully
4. Use multiple FROM stages: first stage builds (with build tools), second stage copies only the binary/artifacts (small final image)
5. Each RUN creates a layer; combining into one keeps layers small and prevents intermediate debris from taking space
6. `FROM` → `WORKDIR` → `COPY package*.json ./` → `RUN npm install` → `COPY . .` → `CMD`
7. Excludes files from the build context; reduces build time, image size, and prevents sensitive files from being included
8. `docker build --build-arg VAR=value .` and `ARG VAR` in Dockerfile
9. `docker build --no-cache -t myapp .`
10. Documentation only — tells users/tools which port the container listens on; does NOT automatically publish the port

---

## Self-Assessment: 703 — Kubernetes

### 703.1 Architecture

1. Name and describe all control plane components.
2. Name and describe all worker node components.
3. What is etcd and what does it store?
4. What is the kubeconfig file and where is it located?
5. How do you switch between Kubernetes contexts?

### 703.2 Basic Operations

1. What is the difference between `kubectl apply` and `kubectl create`?
2. What command lists all pods in all namespaces?
3. How do you get a shell inside a running pod?
4. How do you roll back a Deployment to the previous version?
5. What is the difference between ClusterIP, NodePort, and LoadBalancer Service types?
6. What command scales a Deployment named "myapp" to 5 replicas?
7. How do you update a Deployment's container image?
8. What is the difference between ConfigMap and Secret?
9. What are the three PVC access modes? What does each mean?
10. What command drains a node safely before maintenance?
11. How do you decode a base64-encoded Secret value from kubectl output?
12. What does `kubectl rollout restart deployment/myapp` do?
13. What is a DaemonSet? When would you use one?
14. What is the purpose of `kubectl port-forward`?
15. How do labels relate to Services and Deployments?

**Answers:**
1. `kubectl apply`: idempotent (create or update); `kubectl create`: fails if resource already exists
2. `kubectl get pods -A` (or `--all-namespaces`)
3. `kubectl exec -it <pod> -- bash`
4. `kubectl rollout undo deployment/myapp`
5. ClusterIP: internal only; NodePort: accessible via NodeIP:port; LoadBalancer: external IP from cloud LB
6. `kubectl scale deployment myapp --replicas=5`
7. `kubectl set image deployment/myapp <container>=<image>:<tag>`
8. ConfigMap: non-sensitive data; Secret: sensitive data (base64 encoded in YAML, `data:` field)
9. RWO (ReadWriteOnce): one node R/W; ROX (ReadOnlyMany): many nodes read-only; RWX (ReadWriteMany): many nodes R/W
10. `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data`
11. `kubectl get secret mysecret -o jsonpath='{.data.key}' | base64 -d`
12. Triggers a rolling restart of all pods in the deployment (new pods replace old ones)
13. Ensures one pod runs on every node; used for log agents, monitoring agents, network plugins
14. Forward a local port to a port on a pod or service (useful for local access without exposing externally)
15. Service uses `selector` matching pod `labels`; Deployment `selector.matchLabels` must match pod template `labels`

### 703.3 Helm

1. What is the difference between a Helm chart and a Helm release?
2. How do you install a chart and override a value?
3. How do you upgrade an existing release?
4. What command is used to do an "install or upgrade" in a single command?
5. How do you list all Helm releases in all namespaces?

---

## Self-Assessment: 704 — Security and Observability

### 704.1 Security

1. What is a CVE? What does the ID format look like?
2. What CVSS score range represents "Critical" severity?
3. What is an SBOM and what two standards define it?
4. What is SQL injection? How is it prevented?
5. What is the difference between XSS and CSRF?
6. What is OAuth 2.0? Is it an authentication or authorization protocol?
7. What does OIDC add on top of OAuth 2.0?
8. What is TOTP and how often does the code change?
9. Why is SHA-256 not suitable for password hashing?
10. What is password salting and what attack does it prevent?

**Answers:**
1. Common Vulnerability and Exposure — unique identifier for a known vulnerability; format: `CVE-YEAR-NNNNN` (e.g., CVE-2021-44228)
2. 9.0–10.0
3. Software Bill of Materials — inventory of all software components; SPDX (Linux Foundation) and CycloneDX (OWASP)
4. Malicious SQL injected into input fields to alter database queries; prevented with parameterized queries / prepared statements
5. XSS: inject malicious script executed by other users' browsers; CSRF: tricks authenticated users into making unintended requests
6. Authorization framework (NOT authentication) — allows third-party access to resources without sharing credentials
7. OIDC adds authentication via `id_token` (JWT) with user identity claims
8. Time-based One-Time Password; changes every **30 seconds**
9. SHA-256 is fast (designed for speed); password hashing needs slow algorithms (bcrypt, Argon2, scrypt) to prevent brute force
10. Adding a random value to each password before hashing; prevents rainbow table attacks by ensuring same password → different hash

### 704.2 Prometheus

1. What is the Prometheus "pull model"? How does it differ from push-based systems?
2. What is the Pushgateway used for?
3. What are the four Prometheus metric types?
4. Why should you use `rate()` on a counter instead of directly querying the counter?
5. What is the difference between `rate()` and `irate()`?
6. Write a PromQL query for CPU usage percentage per instance.
7. Write a PromQL query for 95th percentile request duration from a histogram.
8. What does `for: 5m` mean in an alerting rule?
9. What is a recording rule? When is it useful?
10. What port does Node Exporter run on by default?

**Answers:**
1. Prometheus periodically scrapes (pulls) /metrics endpoints from targets; push systems have agents push to a central receiver
2. Accept metrics from short-lived batch jobs that end before Prometheus can scrape them
3. Counter, Gauge, Histogram, Summary
4. Counters reset on restart; `rate()` handles resets and gives meaningful per-second rate
5. `rate()`: average over the full range window; `irate()`: instant rate from last 2 samples (more responsive, more noisy)
6. `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`
7. `histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))`
8. The condition must be true continuously for 5 minutes before the alert fires (prevents flapping)
9. Precomputes expensive PromQL into a new time series; useful for slow/complex queries used frequently in dashboards
10. 9100

### 704.3 Log Management

1. What are the four components of the ELK Stack?
2. What is the difference between Loki and Elasticsearch?
3. What is structured logging? What format is typically used?
4. What is Fluentd? How does FluentBit differ?

### 704.4 Tracing

1. What is the difference between a trace and a span?
2. What is context propagation in distributed tracing?
3. What are the W3C TraceContext HTTP headers?
4. What are the five OpenTelemetry span kinds?
5. What is Jaeger used for?

**Answers (704.4):**
1. Trace: complete path of a request across all services; span: single unit of work within one service
2. Passing trace ID and span ID across service boundaries (HTTP headers) so all spans can be correlated into one trace
3. `traceparent` and `tracestate`
4. SERVER, CLIENT, PRODUCER, CONSUMER, INTERNAL
5. Distributed tracing backend with UI for searching and visualizing traces from distributed systems

---

## Practice Lab Checklist

Complete each lab before the exam:

### Git Labs
- [ ] Initialize repo, create feature branch, make commits, merge to main
- [ ] Create merge conflict and resolve it manually
- [ ] Rebase a feature branch onto main
- [ ] Tag a release (`-a` annotated tag) and push it
- [ ] Use `git stash`, do other work, then `stash pop`
- [ ] Cherry-pick a commit from another branch

### Docker Labs
- [ ] Run nginx detached with port mapping, verify with curl
- [ ] Build a Python/Node app image with multi-stage Dockerfile
- [ ] Create user-defined network, run 2 containers, verify DNS resolution
- [ ] Run container with named volume, stop it, start new container with same volume
- [ ] Use Docker Compose with 3 services (app + db + reverse proxy)
- [ ] Scan an image with `trivy image <name>`

### Kubernetes Labs
- [ ] Apply a Deployment YAML, scale it, verify rollout
- [ ] Perform a rolling update using `kubectl set image`
- [ ] Roll back a deployment with `kubectl rollout undo`
- [ ] Create a ClusterIP Service and port-forward to it locally
- [ ] Create a ConfigMap and mount it as env vars in a Pod
- [ ] Create a Secret and mount as env vars
- [ ] Create a PVC and attach it to a Pod
- [ ] Install a Helm chart, upgrade it, roll it back

### Prometheus Labs
- [ ] Run Prometheus + Node Exporter + Grafana with Docker Compose
- [ ] Write prometheus.yml with static scrape config
- [ ] Query CPU usage with PromQL in Prometheus UI
- [ ] Import Node Exporter dashboard (ID 1860) in Grafana
- [ ] Write an alerting rule and verify it appears in Prometheus UI
