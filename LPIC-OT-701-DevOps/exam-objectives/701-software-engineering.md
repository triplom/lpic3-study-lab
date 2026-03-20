# 701 Software Engineering — LPIC-OT 701

## Objectives Covered
- **701.1** Modern Software Development (weight: 6)
- **701.2** Standard Components and Platforms for Software (weight: 3)
- **701.3** Source Code Management (weight: 6)
- **701.4** Continuous Integration and Continuous Delivery (weight: 3)
- **701.5** Software Composition, Licensing and Open Source (weight: 2)

---

## 701.1 Modern Software Development (weight: 6)

### Service-Oriented Architecture (SOA) vs Microservices

| Aspect | SOA | Microservices |
|--------|-----|---------------|
| Granularity | Coarse-grained services | Fine-grained services |
| Communication | Enterprise Service Bus (ESB) | Direct APIs (HTTP/gRPC/messaging) |
| Deployment | Often monolithic | Independently deployable |
| Data | Shared database common | Each service owns its data |
| Team ownership | Shared ownership | Per-service team ownership |

**Microservices principles:**
- Single Responsibility — each service does one thing
- Independent deployment — no shared release cycles
- Failure isolation — one service failing doesn't cascade
- Technology heterogeneity — each service can use different stack
- Decentralized data management

### REST API Concepts

```
HTTP Methods:
  GET    — retrieve resource (idempotent, no side effects)
  POST   — create resource
  PUT    — replace resource (idempotent)
  PATCH  — partial update
  DELETE — delete resource (idempotent)

HTTP Status Codes:
  2xx — Success: 200 OK, 201 Created, 204 No Content
  3xx — Redirect: 301 Moved, 302 Found
  4xx — Client error: 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests
  5xx — Server error: 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable

REST Constraints:
  - Stateless: server holds no client session state
  - Uniform interface: standard methods and URIs
  - Client-server separation
  - Cacheable responses
  - Layered system
```

**JSON basics:**
```json
{
  "id": 1,
  "name": "Alice",
  "roles": ["admin", "user"],
  "active": true,
  "metadata": { "created": "2026-01-01" }
}
```

**API versioning strategies:**
- URI versioning: `/api/v1/users`
- Header versioning: `Accept: application/vnd.api+json;version=1`
- Query param: `/api/users?version=1`

### Cloud-Native Application Properties

The **12-Factor App** methodology (key factors for exam):

| Factor | Principle |
|--------|-----------|
| Codebase | One codebase, many deploys |
| Dependencies | Explicitly declare and isolate |
| Config | Store config in environment (not code) |
| Backing services | Treat as attached resources |
| Build/release/run | Strictly separate stages |
| Processes | Execute app as stateless processes |
| Port binding | Export services via port binding |
| Concurrency | Scale out via the process model |
| Disposability | Fast startup and graceful shutdown |
| Dev/prod parity | Keep environments similar |
| Logs | Treat logs as event streams |
| Admin processes | Run as one-off processes |

**Cloud-native characteristics:**
- **Immutable servers** — never modify running servers; replace instead
- **Loose coupling** — services communicate through well-defined APIs
- **Stateless** — state stored in backing services (DB, cache, object store)
- **Containerized** — packaged as containers for consistency
- **Horizontally scalable** — add instances, not bigger machines

### DevOps and Agile

**DevOps:** Cultural and technical movement to break down silos between development and operations.

Key practices:
- Continuous Integration (CI)
- Continuous Delivery/Deployment (CD)
- Infrastructure as Code (IaC)
- Monitoring and observability
- Shared ownership of reliability

**Agile principles** (exam awareness):
- Iterative development in short sprints
- Working software over documentation
- Customer collaboration over contract negotiation
- Responding to change over following a plan

**Test-driven development (TDD):**
1. Write failing test first (Red)
2. Write minimum code to pass (Green)
3. Refactor (Refactor)

### Data Persistence and Session Handling

| Concern | Approach |
|---------|----------|
| Sessions | Store server-side (Redis) or client-side (JWT) |
| Stateless services | No session state on server; use tokens |
| Transactions | ACID properties in relational DBs; eventual consistency in distributed |
| Concurrency | Optimistic locking, pessimistic locking, queues |
| Caching | Redis/Memcached for frequently read data |

---

## 701.2 Standard Components and Platforms for Software (weight: 3)

### Object Storage

- **Concept:** Store data as objects (flat namespace) vs files (hierarchy) vs blocks
- **Features:** unlimited scale, HTTP access, versioning, ACLs, lifecycle policies
- **AWS S3 terminology:** Buckets (containers), Objects (files + metadata), Keys (paths)
- **S3 API:** Standard interface; many implementations (MinIO, Ceph RGW, GCS)
- **ACL types:** private, public-read, public-read-write, authenticated-read

```
S3 URI format: s3://bucket-name/path/to/object
```

### Databases

| Type | Examples | Use Case |
|------|----------|----------|
| Relational (SQL) | MySQL, MariaDB, PostgreSQL | Structured data, ACID, joins |
| Document (NoSQL) | MongoDB | JSON documents, flexible schema |
| Key-Value | Redis, etcd | Sessions, caching, pub/sub |
| Time-series | InfluxDB, Prometheus TSDB | Metrics, sensor data |
| Search | Elasticsearch, OpenSearch | Full-text search, log analysis |
| Wide-column | Cassandra | High-write, distributed |

### Message Brokers and Queues

| Tool | Protocol | Use Case |
|------|----------|----------|
| **Kafka** | Custom (TCP) | High-throughput event streaming, log aggregation |
| **MQTT** | MQTT | IoT, lightweight pub/sub, low bandwidth |
| RabbitMQ | AMQP | Traditional message queuing, routing |
| Redis Pub/Sub | Redis protocol | Simple publish-subscribe patterns |

**Key concepts:**
- **Topic/Queue** — named channel for messages
- **Producer** — publishes messages
- **Consumer/Subscriber** — reads messages
- **Broker** — routes messages
- **Consumer group** (Kafka) — parallel consumption

### Compute and Platform Models

| Model | Abbreviation | What's managed by provider | Examples |
|-------|--------------|---------------------------|----------|
| Infrastructure as a Service | IaaS | Hardware, networking | EC2, Azure VMs, GCE |
| Platform as a Service | PaaS | OS, runtime, middleware | Heroku, App Engine, Cloud Run |
| Software as a Service | SaaS | Everything | Gmail, Salesforce |
| Function as a Service | FaaS | Everything + scaling | Lambda, Cloud Functions |
| Container as a Service | CaaS | Container orchestration | EKS, GKE, AKS |

**CDN (Content Delivery Network):**
- Distributes static assets from edge nodes closer to users
- Reduces latency, offloads origin server
- Examples: Cloudflare, AWS CloudFront, Fastly

**IAM (Identity and Access Management):**
- Controls who (identity) can do what (permissions) on which resources
- Roles, policies, groups in cloud platforms
- Principle of least privilege

---

## 701.3 Source Code Management — Git (weight: 6)

### Git Core Concepts

```
Working Tree → Staging Area (Index) → Local Repository → Remote Repository
              git add              git commit          git push
```

**Object types:**
- **Blob** — file content
- **Tree** — directory listing (references blobs and other trees)
- **Commit** — snapshot + metadata (author, message, parent)
- **Tag** — named reference to a commit (lightweight or annotated)

**References:**
- `HEAD` — pointer to current branch/commit
- `main` / `master` — default branch name
- `origin` — default remote name
- `FETCH_HEAD`, `MERGE_HEAD`, `CHERRY_PICK_HEAD` — operation refs

### Essential Git Commands

```bash
# Repository setup
git init                              # create new repo
git clone https://host/repo.git       # clone remote repo
git clone --depth 1 https://host/repo # shallow clone

# Staging and committing
git add file.txt                      # stage file
git add .                             # stage all changes
git add -p                            # interactive staging (patch mode)
git commit -m "message"               # commit staged changes
git commit --amend                    # amend last commit (local only)
git commit -a -m "message"            # stage tracked + commit

# Status and inspection
git status                            # working tree status
git log --oneline --graph --all       # visual commit history
git log -p                            # show patches
git diff                              # unstaged changes
git diff --staged                     # staged changes
git show HEAD                         # show last commit
git blame file.txt                    # line-by-line authorship

# Branches
git branch                            # list local branches
git branch -a                         # list all (local + remote)
git branch feature/login              # create branch
git switch feature/login              # switch branch (modern)
git checkout -b feature/login         # create and switch (old style)
git branch -d feature/login           # delete merged branch
git branch -D feature/login           # force delete

# Merging
git merge feature/login               # merge into current branch (creates merge commit)
git merge --no-ff feature/login       # always create merge commit
git merge --squash feature/login      # squash all commits into one staged change

# Rebasing
git rebase main                       # rebase current branch onto main
git rebase -i HEAD~3                  # interactive rebase (last 3 commits)
git rebase --abort                    # abort in-progress rebase
git rebase --continue                 # continue after resolving conflict

# Tags
git tag v1.0.0                        # lightweight tag
git tag -a v1.0.0 -m "Release 1.0"   # annotated tag
git tag -l                            # list tags
git push origin v1.0.0               # push specific tag
git push origin --tags               # push all tags

# Remote operations
git remote -v                         # show remotes
git remote add origin https://...     # add remote
git fetch origin                      # fetch without merge
git pull origin main                  # fetch + merge
git pull --rebase origin main         # fetch + rebase
git push origin main                  # push to remote
git push -u origin main               # push and set upstream

# Stashing
git stash                             # stash current changes
git stash pop                         # apply and remove last stash
git stash list                        # list stashes
git stash apply stash@{0}             # apply without removing

# Submodules
git submodule add https://repo.git path/   # add submodule
git submodule init                         # initialize
git submodule update --init --recursive    # pull submodule content
git clone --recurse-submodules https://... # clone with submodules
```

### Merge Conflict Resolution

```bash
# When merge fails:
git merge feature
# CONFLICT (content): Merge conflict in file.txt

# Conflict markers in file:
<<<<<<< HEAD
current branch content
=======
incoming branch content
>>>>>>> feature

# Steps:
# 1. Edit file to resolve conflict (remove markers)
# 2. git add file.txt
# 3. git commit
```

### .gitignore

```gitignore
# Ignore build artifacts
target/
*.class
*.pyc
__pycache__/

# Ignore secrets
.env
*.key
credentials.json

# Ignore OS files
.DS_Store
Thumbs.db

# Ignore IDE files
.vscode/
.idea/
*.swp

# Track specific file even if parent is ignored
!important.log
```

### SVN vs CVS vs Git Comparison

| Feature | CVS | SVN | Git |
|---------|-----|-----|-----|
| Model | Centralized | Centralized | Distributed |
| Branching | File-based, slow | Directory copy | Cheap, instant |
| Merging | Difficult | Better | Excellent |
| Offline work | No | No | Yes (local commits) |
| Atomic commits | No | Yes | Yes |
| Rename tracking | No | Limited | Yes |

---

## 701.4 Continuous Integration and Continuous Delivery (weight: 3)

### CI/CD Pipeline Stages

```
Source Code → Build → Unit Tests → Integration Tests → Artifact → Staging → Production
   (Git)     (compile)  (fast)      (slower)          (store)    (deploy)   (release)
```

**Continuous Integration (CI):**
- Every code push triggers automated build and test
- Fast feedback on broken code
- Prevents "integration hell"

**Continuous Delivery (CD):**
- Code is always in deployable state
- Release is a manual decision (last step)

**Continuous Deployment:**
- Every passing pipeline is automatically deployed to production
- No manual gate

### Deployment Strategies

| Strategy | Description | Rollback |
|----------|-------------|----------|
| **Blue-Green** | Two identical environments; switch traffic | Instant — switch back |
| **Canary** | Gradually shift traffic to new version | Reduce traffic to 0% |
| **A/B Testing** | Route different users to different versions | Feature flag off |
| **Rolling Update** | Replace instances one by one | Rollback deployment |
| **Feature Toggles** | Deploy code disabled; enable via flag | Toggle off |

**Preview releases / Preview environments:** Temporary environments per PR/branch for testing before merge.

### GitOps

- Infrastructure state defined in Git repositories
- **Reconciliation loop:** Controller continuously compares desired state (Git) vs actual state (cluster) and corrects drift
- Tools: **Flux CD**, **Argo CD**
- Principle: Git is the single source of truth

### Semantic Versioning

```
MAJOR.MINOR.PATCH  (e.g., 2.4.1)

MAJOR — breaking changes
MINOR — new features, backward compatible
PATCH — bug fixes, backward compatible

Pre-release: 2.4.1-alpha.1, 2.4.1-beta.2, 2.4.1-rc.1
Build metadata: 2.4.1+build.123
```

### Artifact Management

- **Artifactory** / **Nexus** — artifact repository managers
- Store: Docker images, npm packages, Maven JARs, Python wheels, Helm charts
- **Build cache** — reuse layers/modules across builds to speed up CI

### CI/CD Platforms (Awareness)

| Platform | Type | Notes |
|----------|------|-------|
| **Jenkins** | Self-hosted | Declarative Pipeline (Jenkinsfile); Groovy DSL |
| **GitLab CI** | Integrated / SaaS | `.gitlab-ci.yml`; stages, jobs, artifacts |
| **GitHub Actions** | SaaS | `.github/workflows/*.yml` |
| **CircleCI** | SaaS | YAML config; Docker-native |
| **Argo CD** | GitOps | Kubernetes-native CD controller |
| **Flux CD** | GitOps | Kubernetes reconciliation operator |

**Jenkinsfile (Declarative Pipeline) example:**
```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps { sh 'make build' }
        }
        stage('Test') {
            steps { sh 'make test' }
        }
        stage('Deploy') {
            steps { sh 'kubectl apply -f k8s/' }
        }
    }
}
```

---

## 701.5 Software Composition, Licensing and Open Source (weight: 2)

### Software Composition

Modern applications are assembled from:
- **Direct dependencies** — explicitly listed (package.json, requirements.txt, pom.xml)
- **Transitive dependencies** — dependencies of dependencies
- **Software Bill of Materials (SBOM)** — complete inventory of all components in a software product

**Dependency managers:**
| Language | Manager | Config file |
|----------|---------|-------------|
| JavaScript/Node | npm, yarn | `package.json` |
| Python | pip | `requirements.txt` |
| Java | Maven, Gradle | `pom.xml`, `build.gradle` |
| PHP | Composer | `composer.json` |
| Go | Go modules | `go.mod` |
| Ruby | Bundler | `Gemfile` |

### Open Source License Types

**Copyleft licenses (share-alike):**
| License | Copyleft Strength | Notes |
|---------|-------------------|-------|
| **GPL v2/v3** | Strong | Derivative works must be GPL; most common copyleft |
| **LGPL** | Weak/Lesser | Libraries can be linked by proprietary software |
| **AGPL** | Network copyleft | GPL + covers server-side use (SaaS loophole closed) |

**Permissive licenses (minimal restrictions):**
| License | Notes |
|---------|-------|
| **MIT** | Most permissive; attribution required |
| **BSD 2-Clause** | Similar to MIT |
| **BSD 3-Clause** | Adds non-endorsement clause |
| **Apache 2.0** | Permissive + patent grant + NOTICE file |

**License compatibility:**
- GPL + MIT → OK (MIT code can go into GPL project)
- GPL + Apache 2.0 → Only GPL v3 (patent grant clause incompatible with GPLv2)
- AGPL in proprietary → Not allowed (AGPL requires source release)
- MIT in proprietary → Allowed (attribution required)

**Proprietary software:** Source not available; typically licensed per-seat or per-instance.

**Free Software (FSF definition):**
- Freedom 0: Run the program for any purpose
- Freedom 1: Study and change the source
- Freedom 2: Redistribute copies
- Freedom 3: Distribute modified versions

### SBOM Standards (awareness)
- **SPDX** (Software Package Data Exchange) — Linux Foundation
- **CycloneDX** — OWASP standard
- Used for security audits, compliance, vulnerability tracking
