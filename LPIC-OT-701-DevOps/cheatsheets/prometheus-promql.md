# Prometheus & PromQL Cheatsheet

**LPI 701-200 DevOps Tools Engineer — Objective 704.2**

---

## prometheus.yml Structure

```yaml
global:
  scrape_interval: 15s          # Default scrape frequency
  evaluation_interval: 15s      # Rule evaluation frequency
  scrape_timeout: 10s
  external_labels:
    env: production

alerting:
  alertmanagers:
    - static_configs:
        - targets: [alertmanager:9093]

rule_files:
  - "rules/*.yml"

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node'
    static_configs:
      - targets: ['server1:9100', 'server2:9100']
    scrape_interval: 30s        # Override global

  - job_name: 'dynamic'
    file_sd_configs:
      - files:
          - '/etc/prometheus/targets/*.json'
        refresh_interval: 30s

  - job_name: 'k8s-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: 'true'
```

**File-based SD target file (`targets.json`):**
```json
[
  {
    "targets": ["host1:9100", "host2:9100"],
    "labels": { "env": "prod", "region": "us-east" }
  }
]
```

---

## Metric Types

| Type | Description | Suffix convention |
|------|-------------|-------------------|
| **Counter** | Monotonically increasing; resets on restart | `_total` |
| **Gauge** | Can go up or down | `_bytes`, `_seconds`, `_ratio` |
| **Histogram** | Samples in configurable buckets | `_bucket`, `_count`, `_sum` |
| **Summary** | Client-side quantile calculation | `_count`, `_sum` |

**Exposition format:**
```
# HELP http_requests_total Total HTTP requests processed
# TYPE http_requests_total counter
http_requests_total{method="GET",status="200"} 1234
http_requests_total{method="GET",status="500"} 12
http_requests_total{method="POST",status="201"} 56
```

---

## PromQL Basics

### Selectors

```promql
# All series for metric
http_requests_total

# With labels
http_requests_total{job="api"}
http_requests_total{job="api", status="200"}

# Label matchers
=    exact:       {status="200"}
!=   not equal:   {status!="500"}
=~   regex:       {status=~"2.."}
!~   not regex:   {status!~"5.."}

# Match empty label (metric has no such label)
http_requests_total{region=""}
```

### Vector Types

```promql
# Instant vector — current value
http_requests_total

# Range vector — values over time window
http_requests_total[5m]
http_requests_total[1h]

# Time units: s=seconds, m=minutes, h=hours, d=days, w=weeks, y=years

# Offset — query past values
http_requests_total offset 1h
rate(http_requests_total[5m] offset 24h)

# @ modifier (specific timestamp)
http_requests_total @ 1609459200
```

---

## Rate Functions (for Counters)

```promql
# rate() — per-second average rate (handles counter resets)
# USE FOR: dashboards, slow-changing metrics
rate(http_requests_total[5m])

# irate() — instant rate from last 2 data points (more responsive)
# USE FOR: spiky metrics, real-time visibility
irate(http_requests_total[5m])

# increase() — total increase over time range
# increase(x[t]) = rate(x[t]) * t
increase(http_requests_total[1h])
increase(http_requests_total[1d])

# Rule of thumb:
# Window should be at least 4× scrape_interval
# For scrape_interval=15s, use [1m] minimum
```

---

## Aggregation Operators

```promql
# sum — total across all series
sum(rate(http_requests_total[5m]))

# sum by — keep specified labels
sum by (status) (rate(http_requests_total[5m]))
sum by (job, status) (rate(http_requests_total[5m]))

# sum without — drop specified labels
sum without (instance, pod) (rate(http_requests_total[5m]))

# avg — average
avg(node_memory_MemAvailable_bytes)
avg by (job) (node_memory_MemAvailable_bytes)

# max / min
max(node_cpu_seconds_total)
min by (instance) (node_memory_MemFree_bytes)

# count — number of series
count(up)
count by (job) (up == 1)

# count_values — count series with same value
count_values("version", build_version)

# topk / bottomk — top/bottom N series
topk(5, rate(http_requests_total[5m]))
bottomk(3, node_memory_MemAvailable_bytes)

# quantile — Nth quantile of series values
quantile(0.95, rate(http_requests_total[5m]))
```

---

## Histogram Quantiles

```promql
# 95th percentile request duration
histogram_quantile(0.95,
  rate(http_request_duration_seconds_bucket[5m])
)

# 99th percentile per job
histogram_quantile(0.99,
  sum by (job, le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)

# 50th percentile (median)
histogram_quantile(0.5, rate(http_request_duration_seconds_bucket[5m]))
```

---

## Arithmetic & Comparison

```promql
# Arithmetic operators: + - * / % ^
node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes

# Percentage
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes)
  / node_memory_MemTotal_bytes * 100

# Comparison operators: == != > < >= <=
# Returns series where condition is true
up == 0                              # Down targets
http_requests_total > 1000

# bool modifier — return 0/1 instead of filtering
up == bool 0                         # Returns 0 or 1

# unless / and / or (set operators)
metric_a unless metric_b             # metric_a where no metric_b
metric_a and metric_b                # Both have matching labels
metric_a or metric_b                 # Either
```

---

## Useful PromQL Queries

### CPU Usage
```promql
# CPU idle per core
node_cpu_seconds_total{mode="idle"}

# CPU usage percentage per host
100 - (avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
) * 100)

# CPU usage by mode
sum by (mode) (rate(node_cpu_seconds_total[5m]))
```

### Memory Usage
```promql
# Available memory bytes
node_memory_MemAvailable_bytes

# Memory usage percentage
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes)
  / node_memory_MemTotal_bytes * 100

# Memory used
node_memory_MemTotal_bytes - node_memory_MemFree_bytes
  - node_memory_Buffers_bytes - node_memory_Cached_bytes
```

### Disk Usage
```promql
# Disk usage percentage
(node_filesystem_size_bytes - node_filesystem_free_bytes)
  / node_filesystem_size_bytes * 100

# Disk usage for non-tmpfs filesystems
(node_filesystem_size_bytes{fstype!="tmpfs"} - node_filesystem_free_bytes{fstype!="tmpfs"})
  / node_filesystem_size_bytes{fstype!="tmpfs"} * 100

# Predict disk full (in 4 hours)
predict_linear(node_filesystem_free_bytes[1h], 4*3600) < 0
```

### HTTP Metrics (assuming standard labels)
```promql
# Request rate
rate(http_requests_total[5m])

# Error rate percentage
rate(http_requests_total{status=~"5.."}[5m])
  / rate(http_requests_total[5m]) * 100

# Success rate
sum(rate(http_requests_total{status=~"2.."}[5m]))
  / sum(rate(http_requests_total[5m])) * 100

# 95th percentile latency
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
```

### Target Health
```promql
# Down targets
up == 0

# Targets per job
count by (job) (up)

# Uptime
time() - process_start_time_seconds
```

---

## Alerting Rules

```yaml
# rules/alerts.yml
groups:
  - name: node-alerts
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Instance {{ $labels.instance }} is down"

      - alert: HighCPU
        expr: |
          100 - (avg by (instance) (
            rate(node_cpu_seconds_total{mode="idle"}[5m])
          ) * 100) > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "CPU > 85% on {{ $labels.instance }}"
          description: "CPU usage: {{ $value | humanize }}%"

      - alert: LowDiskSpace
        expr: |
          (node_filesystem_size_bytes - node_filesystem_free_bytes)
            / node_filesystem_size_bytes * 100 > 90
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Disk > 90% on {{ $labels.instance }}:{{ $labels.mountpoint }}"

      - alert: DiskWillFillIn4Hours
        expr: predict_linear(node_filesystem_free_bytes[1h], 4*3600) < 0
        for: 30m
        labels:
          severity: critical
```

---

## Recording Rules

```yaml
groups:
  - name: recording-rules
    rules:
      # Precompute expensive query for faster dashboards
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))

      - record: instance:node_cpu_usage:avg5m
        expr: |
          100 - (avg by (instance) (
            rate(node_cpu_seconds_total{mode="idle"}[5m])
          ) * 100)

      - record: job:http_errors_rate5m
        expr: |
          sum by (job) (rate(http_requests_total{status=~"5.."}[5m]))
```

---

## Common Exporters

| Exporter | Install | Default Port | Key Metrics |
|----------|---------|-------------|-------------|
| **Node Exporter** | `apt install prometheus-node-exporter` | 9100 | CPU, memory, disk, network |
| **Blackbox Exporter** | Docker or binary | 9115 | HTTP/TCP probes, TLS expiry |
| **Pushgateway** | Docker or binary | 9091 | Batch job metrics |
| **cAdvisor** | Docker | 8080 | Container metrics |
| **kube-state-metrics** | Helm | 8080 | K8s object state |

**Node Exporter key metrics:**
```promql
node_cpu_seconds_total{mode="idle"}
node_memory_MemAvailable_bytes
node_memory_MemTotal_bytes
node_filesystem_free_bytes
node_network_receive_bytes_total
node_network_transmit_bytes_total
node_load1 / node_load5 / node_load15
node_disk_read_bytes_total
node_disk_written_bytes_total
```

---

## Prometheus Ports

| Component | Default Port |
|-----------|-------------|
| Prometheus | 9090 |
| Alertmanager | 9093 |
| Pushgateway | 9091 |
| Node Exporter | 9100 |
| Blackbox Exporter | 9115 |
| Grafana | 3000 |

---

## Docker Compose: Monitoring Stack

```yaml
version: "3.9"
services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'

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

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana

  alertmanager:
    image: prom/alertmanager:latest
    ports:
      - "9093:9093"
    volumes:
      - ./alertmanager.yml:/etc/alertmanager/alertmanager.yml

volumes:
  prometheus-data:
  grafana-data:
```

---

## Prometheus API (HTTP)

```bash
# Query
curl 'http://localhost:9090/api/v1/query?query=up'
curl 'http://localhost:9090/api/v1/query_range?query=up&start=...&end=...&step=15s'

# Targets
curl 'http://localhost:9090/api/v1/targets'

# Rules
curl 'http://localhost:9090/api/v1/rules'

# Alerts
curl 'http://localhost:9090/api/v1/alerts'

# Reload config
curl -X POST 'http://localhost:9090/-/reload'

# Health check
curl 'http://localhost:9090/-/healthy'
curl 'http://localhost:9090/-/ready'
```

---

## Grafana Quick Setup

1. Login: http://localhost:3000 (admin/admin)
2. Add data source → Prometheus → URL: `http://prometheus:9090`
3. Import dashboards:
   - Node Exporter Full: **ID 1860**
   - Node Exporter: **ID 11074**
   - K8s cluster: **ID 315**
4. Create panels with PromQL queries
5. Set refresh interval for live dashboards

**Grafana variables (for dynamic dashboards):**
```
$instance → label_values(up, instance)
$job      → label_values(up, job)
```

**Use in PromQL:**
```promql
rate(http_requests_total{job="$job", instance="$instance"}[5m])
```
