# Topic 704: Security and Observability

**Weight: 14 | Exam: 701-200 (LPI DevOps Tools Engineer)**

---

## Table of Contents

- [704.1 Cloud Native Security (Weight: 4)](#7041-cloud-native-security)
- [704.2 Prometheus Monitoring (Weight: 6)](#7042-prometheus-monitoring)
- [704.3 Log Management and Analysis (Weight: 2)](#7043-log-management-and-analysis)
- [704.4 Tracing (Weight: 2)](#7044-tracing)

---

## 704.1 Cloud Native Security

**Weight: 4**

### Key Knowledge Areas
- Understand CVEs, CVSS scoring, and vulnerability databases
- Understand SBOM (Software Bill of Materials)
- Know common web application vulnerabilities
- Understand TLS, X.509, PKI
- Understand authentication and authorization protocols (OAuth2, OpenID Connect, SAML)
- Understand MFA and password security

---

### CVEs and Vulnerability Management

**CVE (Common Vulnerabilities and Exposures):**
- Unique identifier for publicly known security vulnerabilities
- Format: `CVE-YEAR-NUMBER` (e.g., `CVE-2021-44228` = Log4Shell)
- Published at: https://cve.mitre.org / https://nvd.nist.gov

**CVSS (Common Vulnerability Scoring System):**
- Standardized scoring system for severity (v3.1 is current)
- Score: 0.0–10.0

| Score | Severity |
|-------|----------|
| 0.0 | None |
| 0.1–3.9 | Low |
| 4.0–6.9 | Medium |
| 7.0–8.9 | High |
| 9.0–10.0 | Critical |

**CVSS v3 Base Metrics:**
- **Attack Vector (AV):** Network, Adjacent, Local, Physical
- **Attack Complexity (AC):** Low, High
- **Privileges Required (PR):** None, Low, High
- **User Interaction (UI):** None, Required
- **Scope (S):** Unchanged, Changed
- **Confidentiality/Integrity/Availability Impact:** None, Low, High

**Vulnerability lifecycle:**
1. Discovery → 2. CVE assignment → 3. Vendor notified (embargo) → 4. Public disclosure → 5. Patch released → 6. Users update

**Tools for scanning:**
```bash
# Trivy — scan images, filesystems, repos
trivy image nginx:latest
trivy fs /path/to/project
trivy repo https://github.com/org/repo

# Grype — vulnerability scanner
grype nginx:latest

# Docker Scout
docker scout cves myimage:tag
```

---

### SBOM (Software Bill of Materials)

An SBOM is a formal, machine-readable inventory of all software components in an application, including:
- Direct dependencies
- Transitive dependencies
- Versions
- Licenses
- Known vulnerabilities

**SBOM Standards:**

| Standard | Org | Format | Use |
|----------|-----|--------|-----|
| **SPDX** | Linux Foundation | JSON, YAML, RDF, tag-value | License compliance |
| **CycloneDX** | OWASP | JSON, XML | Security analysis |
| **SWID** | ISO/IEC 19770 | XML | Software identification |

**Generate SBOM with Syft:**
```bash
# Install syft
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh

# Generate SBOM for a container image
syft nginx:latest -o spdx-json > sbom.spdx.json
syft nginx:latest -o cyclonedx-json > sbom.cdx.json

# Scan SBOM for vulnerabilities with Grype
grype sbom:./sbom.spdx.json
```

**Supply chain security:**
- Sign images with **Cosign** (Sigstore project)
- Verify image signatures before deployment
- Use **SLSA** (Supply-chain Levels for Software Artifacts) framework
- Pin dependency versions and use lock files

---

### Web Application Vulnerabilities

**OWASP Top 10 (awareness):**

| Vulnerability | Description | Mitigation |
|---------------|-------------|------------|
| **SQL Injection (SQLi)** | Malicious SQL in input fields alters queries | Parameterized queries / prepared statements |
| **Cross-Site Scripting (XSS)** | Inject scripts into pages viewed by others | Output encoding, Content-Security-Policy |
| **Cross-Site Request Forgery (CSRF)** | Force user to execute unwanted actions | CSRF tokens, SameSite cookies |
| **Broken Access Control** | Users access unauthorized resources | Proper authorization checks |
| **Security Misconfiguration** | Default creds, verbose errors, unnecessary services | Hardening, least privilege |
| **Insecure Deserialization** | Untrusted data deserialized to execute code | Validate/sanitize input |
| **Sensitive Data Exposure** | Unencrypted PII, passwords, keys | Encryption at rest and in transit |

**CORS (Cross-Origin Resource Sharing):**
- Browser security mechanism controlling cross-origin API access
- Server sets `Access-Control-Allow-Origin` header
- Misconfigured CORS can expose APIs to unauthorized origins

**Buffer Overflow:**
- Writing data beyond allocated memory buffer
- Can overwrite return addresses, execute arbitrary code
- Mitigated by: bounds checking, ASLR, stack canaries, W^X (NX bit)

---

### TLS, X.509, PKI

**TLS (Transport Layer Security):**
- Protocol for encrypted communication (successor to SSL)
- TLS 1.2 and 1.3 are current; 1.0/1.1 deprecated
- Uses asymmetric crypto for key exchange, symmetric for data transfer

**TLS Handshake (TLS 1.3 simplified):**
```
Client                         Server
  → ClientHello (supported ciphers, TLS version)
  ← ServerHello + Certificate + ServerHelloDone
  Client verifies certificate chain
  → ClientKeyExchange (or key agreement)
  → ChangeCipherSpec + Finished
  ← ChangeCipherSpec + Finished
  [Encrypted data exchange]
```

**X.509 Certificate fields:**
| Field | Description |
|-------|-------------|
| Subject | Owner of the certificate (CN, O, OU, C) |
| Issuer | CA that signed the certificate |
| Validity | Not Before / Not After dates |
| Subject Alternative Names (SAN) | Additional hostnames/IPs |
| Public Key | RSA, ECDSA key |
| Signature | CA's digital signature |
| Serial Number | Unique ID within CA |
| Key Usage | Purpose: digitalSignature, keyEncipherment |
| Extended Key Usage | serverAuth, clientAuth, codeSigning |

**PKI (Public Key Infrastructure):**
```
Root CA (self-signed)
  └── Intermediate CA
        └── End-entity certificate (server/client)
```

**Certificate management commands:**
```bash
# View certificate
openssl x509 -in cert.pem -text -noout

# Check certificate chain
openssl verify -CAfile ca-bundle.pem cert.pem

# Generate self-signed cert
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes

# Check TLS connection
openssl s_client -connect example.com:443

# Generate CSR
openssl req -newkey rsa:2048 -keyout server.key -out server.csr -nodes
```

**Asymmetric cryptography:**
- Public key: freely distributed; used to encrypt or verify signatures
- Private key: kept secret; used to decrypt or create signatures
- RSA: widely used; key pairs based on prime factorization
- ECDSA: elliptic curve; smaller keys, same security
- Key sizes: RSA 2048/4096 bit; ECDSA 256/384/521 bit

---

### Authentication and Authorization Protocols

#### OAuth 2.0

Authorization framework (not authentication):
- Allows third-party apps to access user resources without sharing credentials

**OAuth 2.0 Grant Types:**

| Grant Type | Use Case |
|------------|---------|
| **Authorization Code** | Web apps (most secure; uses redirect + code exchange) |
| **Authorization Code + PKCE** | Mobile/SPA apps (no client secret) |
| **Client Credentials** | Server-to-server (machine identity) |
| **Device Code** | CLI tools, smart TVs |
| **Implicit** (deprecated) | Old SPAs (avoid) |

**Authorization Code Flow:**
```
1. User clicks "Login with GitHub"
2. App redirects → Authorization Server (GitHub)
3. User authenticates + grants permissions
4. Auth Server redirects back with authorization_code
5. App exchanges code + client_secret → access_token + refresh_token
6. App uses access_token to call GitHub API
```

**Key tokens:**
- `access_token` — short-lived; used to access APIs
- `refresh_token` — long-lived; exchange for new access token
- `id_token` — JWT with user identity (OpenID Connect only)

---

#### OpenID Connect (OIDC)

Authentication layer on top of OAuth 2.0:
- OAuth 2.0 answers "can this app access this resource?"
- OIDC answers "who is this user?"
- Adds `id_token` (JWT) with user claims
- Discovery endpoint: `/.well-known/openid-configuration`

**JWT (JSON Web Token) structure:**
```
header.payload.signature

Header: {"alg":"RS256","typ":"JWT"}
Payload: {"sub":"1234","name":"Alice","iss":"https://auth.example.com","exp":1234567890}
Signature: RS256(base64(header) + "." + base64(payload), private_key)
```

---

#### SAML (Security Assertion Markup Language)

XML-based SSO protocol (older, enterprise-focused):
- Used for federated identity between organizations
- Identity Provider (IdP) → Service Provider (SP)
- Common in enterprise SSO (Okta, Active Directory Federation Services)

**SAML vs OAuth/OIDC:**
| | SAML | OAuth 2.0 | OIDC |
|--|------|-----------|------|
| Format | XML | JSON | JSON (JWT) |
| Use | SSO, enterprise | Authorization | Authentication |
| Age | 2002 | 2012 | 2014 |
| Mobile | Poor | Good | Good |

---

#### SSO (Single Sign-On)

Allows one login to access multiple applications. Implementations:
- SAML-based SSO
- OIDC-based SSO
- Kerberos (network SSO)
- LDAP integration

---

### Multi-Factor Authentication (MFA)

**Authentication factors:**
| Factor | Examples |
|--------|---------|
| Something you **know** | Password, PIN |
| Something you **have** | TOTP app, hardware token, SMS |
| Something you **are** | Fingerprint, face, iris |

**TOTP (Time-based One-Time Password):**
- RFC 6238 standard
- Generates 6-digit code that changes every 30 seconds
- Based on: `TOTP = HOTP(secret, floor(time/30))`
- Apps: Google Authenticator, Authy, FreeOTP, andOTP

**OTP (One-Time Password):**
- Used once; can be TOTP or HOTP (counter-based)
- HOTP (HMAC-based OTP): counter-based; RFC 4226

---

### Password Security

**Password hashing:**
- Never store plaintext passwords
- Use slow, adaptive hashing algorithms:

| Algorithm | Notes | Recommended |
|-----------|-------|-------------|
| **bcrypt** | Adaptive cost factor; most widely used | Yes |
| **scrypt** | Memory-hard; resistant to GPU attacks | Yes |
| **Argon2** | Winner of Password Hashing Competition | Yes (preferred) |
| **PBKDF2** | Used in standards; lower memory-hardness | Acceptable |
| MD5 / SHA-1 / SHA-256 | Fast → insecure for passwords | No |

**Password salting:**
- Random value appended to password before hashing
- Prevents rainbow table attacks
- Ensures same password → different hash for each user
- Salt stored alongside hash (not secret)

```python
# Python example (bcrypt)
import bcrypt

# Hash
password = b"mysecretpassword"
salt = bcrypt.gensalt(rounds=12)    # cost factor = 12
hashed = bcrypt.hashpw(password, salt)

# Verify
bcrypt.checkpw(password, hashed)   # True
```

---

## 704.2 Prometheus Monitoring

**Weight: 6**

### Key Knowledge Areas
- Understand Prometheus architecture and pull model
- Configure `prometheus.yml`
- Write PromQL queries
- Understand exporters and Pushgateway
- Integrate with Grafana

---

### Prometheus Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Prometheus Server                      │
│                                                             │
│  ┌─────────────────┐   ┌──────────────┐   ┌────────────┐  │
│  │   Retrieval     │   │   TSDB       │   │  HTTP API  │  │
│  │  (scraper)      │   │  (storage)   │   │  (PromQL)  │  │
│  └────────┬────────┘   └──────────────┘   └────────────┘  │
│           │                                                 │
└───────────┼─────────────────────────────────────────────────┘
            │ HTTP scrape (pull)
    ┌───────┴────────────────────────────────┐
    │                                        │
┌───▼────────┐  ┌────────────┐  ┌──────────▼───┐
│ Node       │  │ App with   │  │ Pushgateway  │
│ Exporter   │  │ /metrics   │  │ (batch jobs) │
│ :9100      │  │ endpoint   │  │ :9091        │
└────────────┘  └────────────┘  └──────────────┘

┌─────────────┐         ┌───────────────┐
│ Alertmanager│◄────────│  Alert Rules  │
│ :9093       │         └───────────────┘
└─────────────┘

┌─────────────┐
│   Grafana   │◄── PromQL queries via HTTP API
│   :3000     │
└─────────────┘
```

**Pull model:** Prometheus **scrapes** targets (pulls `/metrics` endpoint). Targets do NOT push (except via Pushgateway).

---

### Prometheus Components

| Component | Purpose |
|-----------|---------|
| **Prometheus Server** | Core scraper, TSDB storage, PromQL engine, HTTP API |
| **Exporters** | Convert non-native metrics to Prometheus format |
| **Pushgateway** | Accept metrics pushed by short-lived batch jobs |
| **Alertmanager** | Handle alerts: deduplicate, group, route, silence, notify |
| **Grafana** | Visualization dashboards (queries Prometheus via API) |

**Common Exporters:**

| Exporter | Metrics | Port |
|----------|---------|------|
| **Node Exporter** | Host CPU, memory, disk, network | 9100 |
| **Blackbox Exporter** | HTTP/TCP/ICMP probes (external) | 9115 |
| **MySQL Exporter** | MySQL/MariaDB metrics | 9104 |
| **PostgreSQL Exporter** | PostgreSQL metrics | 9187 |
| **Redis Exporter** | Redis metrics | 9121 |
| **cAdvisor** | Container metrics | 8080 |
| **kube-state-metrics** | Kubernetes object state | 8080 |

---

### prometheus.yml Configuration

```yaml
# Global settings apply to all scrape configs
global:
  scrape_interval: 15s          # How often to scrape targets
  evaluation_interval: 15s      # How often to evaluate rules
  scrape_timeout: 10s           # Timeout per scrape
  external_labels:
    cluster: 'prod'
    region: 'us-east-1'

# Alerting configuration
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093

# Rule files (recording rules + alerting rules)
rule_files:
  - "rules/*.yml"
  - "alerts.yml"

# Scrape configurations
scrape_configs:
  # Prometheus self-monitoring
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Node Exporter
  - job_name: 'node'
    static_configs:
      - targets:
          - 'server1:9100'
          - 'server2:9100'
    # Override global interval for this job
    scrape_interval: 30s

  # File-based service discovery
  - job_name: 'dynamic-nodes'
    file_sd_configs:
      - files:
          - '/etc/prometheus/targets/*.json'
          - '/etc/prometheus/targets/*.yaml'
        refresh_interval: 30s

  # Kubernetes pod discovery
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: 'true'

  # HTTP basic auth
  - job_name: 'secured-app'
    static_configs:
      - targets: ['app:8080']
    basic_auth:
      username: prometheus
      password: secret

  # TLS
  - job_name: 'tls-app'
    scheme: https
    tls_config:
      ca_file: /etc/prometheus/ca.crt
      insecure_skip_verify: false
    static_configs:
      - targets: ['app:443']
```

**File-based service discovery target format:**
```json
[
  {
    "targets": ["host1:9100", "host2:9100"],
    "labels": {
      "env": "production",
      "region": "us-east"
    }
  }
]
```

---

### Prometheus Metric Types

| Type | Description | Example |
|------|-------------|---------|
| **Counter** | Monotonically increasing value; resets on restart | HTTP requests total, errors |
| **Gauge** | Can go up or down | Memory usage, temperature, queue size |
| **Histogram** | Samples observations in configurable buckets | Request duration, response size |
| **Summary** | Like histogram but calculates quantiles client-side | Request latency percentiles |

**Metric naming convention:**
```
[namespace_]subsystem_name_unit
http_requests_total          # Counter (always suffix: _total)
process_memory_bytes         # Gauge (unit suffix)
http_request_duration_seconds_bucket   # Histogram bucket
http_request_duration_seconds_count    # Histogram count
http_request_duration_seconds_sum      # Histogram sum
```

**Exposition format:**
```
# HELP http_requests_total Total HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",status="200"} 1234
http_requests_total{method="POST",status="201"} 56
http_requests_total{method="GET",status="500"} 12
```

---

### PromQL (Prometheus Query Language)

#### Data Model

Every time series has:
- **Metric name:** `http_requests_total`
- **Labels:** key-value pairs `{job="api", status="200"}`
- **Timestamp + value**

#### Selectors

```promql
# Select all time series for a metric
http_requests_total

# With label matchers
http_requests_total{job="api"}
http_requests_total{job="api",status="200"}

# Label matching operators
=   exact match:      http_requests_total{status="200"}
!=  not equal:        http_requests_total{status!="500"}
=~  regex match:      http_requests_total{status=~"2.."}
!~  regex not match:  http_requests_total{status!~"5.."}
```

#### Instant Vectors vs Range Vectors

```promql
# Instant vector — current values
http_requests_total

# Range vector — values over time window
http_requests_total[5m]       # Last 5 minutes of samples
http_requests_total[1h]       # Last 1 hour
# Time units: s, m, h, d, w, y

# Offset — look back in time
http_requests_total offset 1h          # Value 1 hour ago
rate(http_requests_total[5m] offset 1h)
```

---

#### PromQL Functions

**Rate functions (for counters):**
```promql
# rate() — per-second average rate over range (handles resets)
rate(http_requests_total[5m])

# irate() — per-second instant rate (last 2 samples; more responsive)
irate(http_requests_total[5m])

# increase() — total increase over range (= rate * duration)
increase(http_requests_total[1h])
```

**When to use:**
- `rate()` — dashboards, alerts (smoothed; handles counter resets)
- `irate()` — spiky metrics, real-time visibility
- `increase()` — "how many X happened in last hour?"

**Aggregation operators:**
```promql
# sum — total across all labels
sum(rate(http_requests_total[5m]))

# sum by — aggregate and keep specified labels
sum by (status) (rate(http_requests_total[5m]))
sum by (job, status) (rate(http_requests_total[5m]))

# sum without — aggregate and drop specified labels
sum without (instance) (rate(http_requests_total[5m]))

# Other aggregation operators:
avg(node_memory_MemAvailable_bytes)
max(node_cpu_seconds_total)
min(node_cpu_seconds_total)
count(up == 1)                          # Count targets that are up
count by (job) (up)
topk(5, rate(http_requests_total[5m]))  # Top 5 series
bottomk(3, rate(http_requests_total[5m]))
```

**Quantiles (histograms):**
```promql
# Calculate 95th percentile from histogram
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))

# 99th percentile per job
histogram_quantile(0.99,
  sum by (job, le) (rate(http_request_duration_seconds_bucket[5m]))
)
```

**Other useful functions:**
```promql
# Arithmetic
node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes

# Percentage
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) /
node_memory_MemTotal_bytes * 100

# CPU usage percentage
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Disk usage percentage
(node_filesystem_size_bytes - node_filesystem_free_bytes) /
node_filesystem_size_bytes * 100

# Uptime
time() - process_start_time_seconds

# Predict disk full in 4 hours
predict_linear(node_filesystem_free_bytes[1h], 4*3600)

# Label replacement
label_replace(metric, "dst_label", "$1", "src_label", "(.*)")

# Boolean (filtering)
up == 0                  # Return only series where up equals 0
http_requests_total > 100   # Return series where value > 100
```

---

#### Alerting Rules

```yaml
# rules/alerts.yml
groups:
  - name: node-alerts
    interval: 1m           # Override global evaluation_interval
    rules:
      - alert: HighCPUUsage
        expr: |
          100 - (avg by (instance) (
            rate(node_cpu_seconds_total{mode="idle"}[5m])
          ) * 100) > 85
        for: 5m             # Must be true for 5 mins before firing
        labels:
          severity: warning
        annotations:
          summary: "High CPU on {{ $labels.instance }}"
          description: "CPU usage is {{ $value | humanize }}% on {{ $labels.instance }}"

      - alert: InstanceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Instance {{ $labels.instance }} is down"

      - alert: DiskAlmostFull
        expr: |
          (node_filesystem_size_bytes - node_filesystem_free_bytes) /
          node_filesystem_size_bytes * 100 > 90
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Disk almost full on {{ $labels.instance }}"

  - name: recording-rules
    rules:
      # Recording rule: precompute expensive query
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))
```

---

### Grafana Integration

```bash
# Start Grafana with Docker
docker run -d \
  --name grafana \
  -p 3000:3000 \
  -v grafana-data:/var/lib/grafana \
  grafana/grafana:latest

# Default credentials: admin/admin
```

**Add Prometheus data source:**
- URL: `http://prometheus:9090`
- Access: Server (default)

**Key Grafana features:**
- Dashboards with panels (graph, stat, gauge, table, heatmap)
- Variables for dynamic filtering
- Templated dashboards
- Alert rules (Grafana-native alerts)
- Dashboard import: grafana.com/grafana/dashboards (Node Exporter = ID 1860)

**Node Exporter Full Dashboard:** Import ID `1860` in Grafana.

---

### Thanos (Awareness)

Long-term storage and multi-cluster querying for Prometheus:
- Sidecar: uploads Prometheus blocks to object storage (S3, GCS)
- Querier: global query view across multiple Prometheus instances
- Store: serves historical blocks from object storage
- Compactor: downsampling and retention

---

## 704.3 Log Management and Analysis

**Weight: 2**

### Key Knowledge Areas
- Know popular log management stacks
- Understand structured logging
- Know log aggregation tools

---

### Log Stack Overview

#### ELK Stack (Elastic Stack)

```
Applications/Systems
       │
       ▼
┌─────────────┐   ┌──────────────┐   ┌─────────────────┐
│  Filebeat   │──▶│  Logstash    │──▶│  Elasticsearch  │
│  (shipper)  │   │ (transform)  │   │   (storage/     │
└─────────────┘   └──────────────┘   │    search)      │
                                     └────────┬────────┘
                                              │
                                     ┌────────▼────────┐
                                     │     Kibana      │
                                     │ (visualization) │
                                     └─────────────────┘
```

| Component | Role |
|-----------|------|
| **Elasticsearch** | Distributed search and analytics engine; stores logs |
| **Logstash** | Data processing pipeline: input → filter → output |
| **Kibana** | Web UI for search, visualization, dashboards |
| **Filebeat** | Lightweight log shipper (runs on each host) |
| **Metricbeat** | Metrics shipper |

**Logstash pipeline:**
```ruby
input {
  beats { port => 5044 }
}
filter {
  grok {
    match => { "message" => "%{COMBINEDAPACHELOG}" }
  }
  date {
    match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
  }
}
output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "nginx-logs-%{+YYYY.MM.dd}"
  }
}
```

---

#### Loki + Promtail (Grafana Stack)

Loki is a log aggregation system designed to work like Prometheus but for logs:
- Does NOT index log content (only labels) → cheaper than Elasticsearch
- Uses same label model as Prometheus
- Query language: **LogQL**

```
Applications
     │
     ▼
┌──────────┐    ┌──────┐    ┌─────────┐
│ Promtail │──▶ │ Loki │◄── │ Grafana │
│(log ship)│    │(stor)│    │  (UI)   │
└──────────┘    └──────┘    └─────────┘
```

**LogQL examples:**
```logql
# Filter logs by label
{job="nginx"} |= "error"

# Parse and filter
{app="myapp"} | json | level = "error"

# Rate of log lines
rate({job="nginx"}[5m])

# Count errors per minute
sum(rate({app="myapp"} |= "ERROR" [1m])) by (pod)
```

---

#### Fluentd / FluentBit

| Tool | Description |
|------|-------------|
| **Fluentd** | Full-featured log collector and processor (Ruby/C) |
| **FluentBit** | Lightweight version for resource-constrained environments (pure C) |

```xml
<!-- Fluentd config example -->
<source>
  @type tail
  path /var/log/nginx/access.log
  tag nginx.access
  format nginx
</source>

<match nginx.**>
  @type elasticsearch
  host elasticsearch
  port 9200
  index_name fluentd
</match>
```

---

#### Graylog

Centralized log management with:
- GELF (Graylog Extended Log Format) input
- Elasticsearch backend
- Web UI with dashboards and alerts
- Stream-based routing

---

### Structured Logging

Log in JSON format for machine parseability:

```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "error",
  "service": "payment-api",
  "trace_id": "abc123def456",
  "span_id": "789xyz",
  "user_id": "usr_12345",
  "message": "Payment processing failed",
  "error": "connection timeout",
  "duration_ms": 5003
}
```

Benefits over unstructured logs:
- Easily parsed and queried
- Supports log correlation via trace/span IDs
- Enables metrics derived from logs

---

## 704.4 Tracing

**Weight: 2**

### Key Knowledge Areas
- Understand distributed tracing concepts
- Know OpenTelemetry (OTel) terminology
- Know popular tracing tools (Jaeger, Grafana Tempo)

---

### Distributed Tracing Concepts

**Why tracing?** In microservices, a single request may span dozens of services. Tracing shows the full request path and where time is spent.

**Core concepts:**

| Term | Definition |
|------|-----------|
| **Trace** | Complete journey of a request through all services |
| **Span** | Single unit of work within a trace (one service call) |
| **Trace ID** | Unique identifier for the entire trace (propagated across services) |
| **Span ID** | Unique identifier for a single span |
| **Parent Span ID** | Links child spans to their parent |
| **Context Propagation** | Passing trace/span IDs across service boundaries (via HTTP headers) |

**Trace visualization:**
```
Trace: abc123 (total: 450ms)
├── Span: api-gateway       [0ms → 450ms]
│   ├── Span: auth-service  [10ms → 30ms]
│   ├── Span: user-service  [35ms → 80ms]
│   └── Span: order-service [85ms → 430ms]
│       ├── Span: db-query  [90ms → 200ms]
│       └── Span: payment   [210ms → 420ms]
```

---

### OpenTelemetry (OTel)

CNCF project providing unified APIs and SDKs for telemetry (traces, metrics, logs):

**Components:**
- **API** — vendor-neutral interfaces (no implementation)
- **SDK** — implementation of the API
- **Collector** — agent/gateway to receive, process, export telemetry
- **OTLP** — OpenTelemetry Protocol (data format)

**Span attributes:**
Key-value metadata on a span:
```python
span.set_attribute("http.method", "GET")
span.set_attribute("http.url", "https://api.example.com/users")
span.set_attribute("http.status_code", 200)
span.set_attribute("db.system", "postgresql")
span.set_attribute("db.statement", "SELECT * FROM users WHERE id = $1")
```

**Span events:**
Time-stamped log entries within a span:
```python
span.add_event("cache miss", {"key": "user:123"})
span.add_event("retry attempt", {"attempt": 2, "delay_ms": 500})
```

**Span links:**
Link a span to other spans (e.g., batch processing relates to many source spans):
```python
span_context = trace.get_current_span().get_span_context()
link = trace.Link(span_context)
new_span = tracer.start_span("batch-job", links=[link])
```

**Span status:**
```python
span.set_status(trace.StatusCode.OK)
span.set_status(trace.StatusCode.ERROR, "Database connection failed")
```

**Span kind:**
| Kind | Description |
|------|-------------|
| `SERVER` | Incoming RPC/HTTP request |
| `CLIENT` | Outgoing RPC/HTTP request |
| `PRODUCER` | Sending a message to queue |
| `CONSUMER` | Receiving a message from queue |
| `INTERNAL` | Internal operation (default) |

---

### Context Propagation

Traces span service boundaries via HTTP headers:

**W3C TraceContext (standard):**
```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             version-traceId(32hex)-parentSpanId(16hex)-flags
tracestate: vendor1=value1,vendor2=value2
```

**B3 Propagation (Zipkin/Jaeger):**
```
X-B3-TraceId: 4bf92f3577b34da6a3ce929d0e0e4736
X-B3-SpanId: 00f067aa0ba902b7
X-B3-Sampled: 1
```

---

### Tracing Tools

#### Jaeger

CNCF tracing tool originally from Uber:
- Web UI for searching and visualizing traces
- Supports OTLP, Jaeger, Zipkin formats
- Backends: Cassandra, Elasticsearch, in-memory

```bash
# Run Jaeger all-in-one (development)
docker run -d \
  --name jaeger \
  -p 16686:16686 \     # Jaeger UI
  -p 4317:4317 \       # OTLP gRPC
  -p 4318:4318 \       # OTLP HTTP
  jaegertracing/all-in-one:latest

# Access UI: http://localhost:16686
```

#### Grafana Tempo

Grafana's distributed tracing backend:
- Stores traces in object storage (S3, GCS, local)
- Integrates with Grafana dashboards
- Supports correlation between traces, logs, and metrics
- Compatible with Jaeger, Zipkin, OTLP formats

**Trace-to-log correlation in Grafana:**
- Use `trace_id` as a shared key between Tempo (traces) and Loki (logs)
- Grafana can jump from a trace to related logs

---

### OTel Python Example

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

# Setup
provider = TracerProvider()
exporter = OTLPSpanExporter(endpoint="http://localhost:4317")
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("my-service")

# Create spans
with tracer.start_as_current_span("process-order") as span:
    span.set_attribute("order.id", "ord_123")
    span.set_attribute("order.total", 99.99)

    with tracer.start_as_current_span("validate-payment") as child:
        child.set_attribute("payment.method", "credit_card")
        child.add_event("payment validated")
```

---

### OTel Collector Configuration

```yaml
# otel-collector-config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 1s

exporters:
  jaeger:
    endpoint: jaeger:14250
    tls:
      insecure: true
  logging:
    loglevel: debug

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [jaeger, logging]
```
