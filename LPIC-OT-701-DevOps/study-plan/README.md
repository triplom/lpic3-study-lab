# Study Plan — LPIC-OT 701 DevOps Tools Engineer

**Total Duration:** 10 weeks  
**Recommended:** 1–2 hours/day, 5 days/week  
**Exam:** 701-200 (version 2.0)

---

## Week-by-Week Breakdown

### Week 1 — Git & Source Code Management (701.3, weight 6)

**Goal:** Master Git fundamentals and advanced workflows used in DevOps.

| Day | Topic |
|-----|-------|
| Mon | Git concepts: repository, working tree, staging area, commits, objects |
| Tue | Branches: create, switch, merge, rebase, fast-forward vs 3-way merge |
| Wed | Remote repositories: clone, fetch, pull, push, upstream tracking |
| Thu | Tags, submodules, `.gitignore`, merge conflicts |
| Fri | Git workflows: GitFlow, trunk-based; SVN vs CVS vs Git comparison |

**Lab:** Git branching and merge conflict resolution (Lab 1)

**Commands to know:**
```
git init, clone, add, commit, status, log, diff, branch, checkout, switch,
merge, rebase, tag, remote, fetch, pull, push, stash, submodule
```

---

### Week 2 — Modern Software Development Concepts (701.1, weight 6)

**Goal:** Understand cloud-native design principles and DevOps culture.

| Day | Topic |
|-----|-------|
| Mon | Service-oriented architecture (SOA) vs microservices |
| Tue | REST APIs: HTTP methods, status codes, JSON, versioning |
| Wed | Cloud-native apps: 12-factor methodology, stateless services |
| Thu | Data storage: sessions, transactions, concurrency, caching |
| Fri | Agile and DevOps: continuous delivery mindset, immutable servers |

**Key concepts:** Loose coupling, REST/JSON, microservices, immutable servers, stateless design, test-driven development (TDD)

---

### Week 3 — Docker: Container Management & Image Building (702.1 + 702.3)

**Goal:** Operate containers and build custom images.

| Day | Topic |
|-----|-------|
| Mon | Docker architecture: daemon, client, registry, image layers |
| Tue | `docker container` lifecycle: run, exec, stop, rm, logs, inspect |
| Wed | Dockerfile: FROM, COPY, ADD, RUN, EXPOSE, USER, WORKDIR, CMD, ENTRYPOINT |
| Thu | Building, tagging, pushing images; `.dockerignore`; OCI image names |
| Fri | Docker networking: bridge, host, overlay, DNS service discovery |

**Lab:** Build a custom Docker image and push to Docker Hub (Lab 2)

---

### Week 4 — Podman & Docker Compose (702.1 + 702.2)

**Goal:** Run rootless containers with Podman; orchestrate multi-container apps.

| Day | Topic |
|-----|-------|
| Mon | Podman: differences from Docker; rootless mode; `podman` CLI |
| Tue | Docker Compose v3: services, networks, volumes, environment |
| Wed | `docker compose up/down/ps/logs/exec/build` |
| Thu | Updating containers with Compose; health checks; dependencies |
| Fri | Container security: non-root users, read-only filesystems, image scanning |

**Lab:** Docker Compose multi-service app (Lab 3)

---

### Week 5 — Kubernetes Architecture & Usage (703.1 + 703.3)

**Goal:** Understand K8s components; use kubectl; install charts with Helm.

| Day | Topic |
|-----|-------|
| Mon | K8s architecture: API Server, etcd, Controller Manager, Scheduler, kubelet |
| Tue | `kubectl` configuration: `~/.kube/config`, contexts, `kubectl config` |
| Wed | `kubectl get/describe/apply/create/delete/edit/explain` |
| Thu | Helm: charts, releases, values; `helm install/upgrade/uninstall/list` |
| Fri | `values.yaml`, `--set`, Kustomize overview, Flux CD / Argo CD awareness |

**Lab:** Deploy an app with kubectl and Helm (Lab 4)

---

### Week 6 — Kubernetes Operations (703.2, weight 7)

**Goal:** Configure and manage real workloads on Kubernetes.

| Day | Topic |
|-----|-------|
| Mon | Pods: YAML structure, `kubectl run`, multi-container pods, init containers |
| Tue | Deployments: replicas, rolling updates, rollback, `kubectl rollout` |
| Wed | Services: ClusterIP, NodePort, LoadBalancer; Ingress controllers |
| Thu | Storage: PersistentVolumes, PersistentVolumeClaims, StorageClasses |
| Fri | ConfigMaps, Secrets, DaemonSets, StatefulSets, Jobs, CronJobs |

**Lab:** Full Kubernetes workload: Deployment + Service + PVC (Lab 5)

---

### Week 7 — Prometheus Monitoring & PromQL (704.2, weight 6)

**Goal:** Set up Prometheus; write meaningful PromQL queries.

| Day | Topic |
|-----|-------|
| Mon | Prometheus architecture: scraping, pull model, exporters, Pushgateway |
| Tue | prometheus.yml: `scrape_configs`, `job_name`, `targets`, file SD |
| Wed | PromQL: instant vectors, range vectors, selectors, labels |
| Thu | PromQL: aggregate functions (sum, avg, max, rate, irate, increase) |
| Fri | Alertmanager rules; Grafana dashboards; Node Exporter, Blackbox Exporter |

**Lab:** Prometheus + Grafana monitoring stack with Docker Compose (Lab 6)

---

### Week 8 — Cloud Native Security (704.1, weight 4)

**Goal:** Understand security threats, mitigations, and auth standards.

| Day | Topic |
|-----|-------|
| Mon | Supply chain security: CVEs, CVE IDs, CVE scores, SBOM |
| Tue | Application security: SQL injection, XSS, buffer overflow, CSRF, CORS |
| Wed | TLS, asymmetric cryptography, X.509 certificates, CAs |
| Thu | OAuth2, OpenID Connect, SAML, SSO — flows and differences |
| Fri | MFA, TOTP, OTP, authenticator apps, password hashing/salting |

---

### Week 9 — CI/CD, Logging & Tracing (701.4 + 704.3 + 704.4)

**Goal:** Understand CI/CD pipelines, log stacks, and distributed tracing.

| Day | Topic |
|-----|-------|
| Mon | CI/CD concepts: build → test → artifact → deploy pipeline |
| Tue | GitOps: reconciliation loops, declarative pipelines; Jenkins and GitLab CI awareness |
| Wed | Deployment strategies: blue-green, canary, A/B testing, feature toggles |
| Thu | Log stacks: ELK (Elasticsearch/Logstash/Kibana), Loki/Promtail, Graylog, Fluentd |
| Fri | Tracing: OpenTelemetry, spans, traces, Jaeger, Grafana Tempo |

---

### Week 10 — Standard Platforms, Licensing & Full Review (701.2 + 701.5)

**Goal:** Cover remaining topics; full exam review and timed practice.

| Day | Topic |
|-----|-------|
| Mon | Cloud platforms: S3/object storage, DBs (MariaDB/Redis/MongoDB), Kafka, MQTT |
| Tue | IaaS/PaaS/SaaS/FaaS concepts; CDNs; IAM in cloud |
| Wed | Open source licenses: GPL, LGPL, AGPL, MIT, BSD, Apache; copyleft vs permissive |
| Thu | Full practice test — all 4 topic areas timed |
| Fri | Review weak areas; re-run labs; read exam tips |

---

## Suggested Daily Routine

```
30 min — Read exam objective file for the day's topic
30 min — Run the associated lab or hands-on commands
15 min — Review the relevant cheatsheet section
15 min — Answer 5-10 practice questions on the topic
```

---

## Milestones

| Week | Milestone |
|------|-----------|
| End of Week 1 | Comfortable with full Git workflow including merge conflicts |
| End of Week 2 | Can explain REST, microservices, 12-factor app |
| End of Week 4 | Can build, run, and compose Docker/Podman containers |
| End of Week 6 | Can deploy and manage workloads on a local K8s cluster |
| End of Week 7 | Can write PromQL queries and build a Grafana dashboard |
| End of Week 10 | Ready to sit the 701-200 exam |
