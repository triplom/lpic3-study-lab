# LPIC-OT 701 — DevOps Tools Engineer

## Certification Overview

| Item | Detail |
|------|--------|
| Exam code | 701-200 |
| Version | 2.0 (Draft) |
| Certification name | Linux Professional Institute DevOps Tools Engineer |
| Track | Open Technology (LPIC-OT) — separate from LPIC-1/2/3 track |
| Questions | ~60 |
| Duration | 90 minutes |
| Prerequisite | None (LPI recommends LPIC-1 level equivalent) |
| Price | ~USD $200 |
| Validity | 5 years |
| Languages | English, Japanese |
| Exam URL | https://www.lpi.org/our-certifications/exam-701-objectives/ |

> **Note:** The LPIC-OT DevOps Tools Engineer is a standalone certification. It does **not** require LPIC-2 like the LPIC-3 exams. Recommended background: LPIC-1 or equivalent experience.

---

## Why This Cert?

The 701 covers the modern DevOps toolchain in full:

- **Git** — source code management
- **Docker & Podman** — container management and image building
- **Kubernetes** — orchestration, deployments, Helm
- **Prometheus & Grafana** — monitoring and PromQL
- **CI/CD** — pipelines, GitOps, artifact management
- **Cloud-native security** — CVEs, OAuth2, TLS, supply chain
- **Logging & Tracing** — ELK/Loki/OpenTelemetry

All tools are available on Kali Linux and runnable in Docker/k3s locally.

---

## Exam Topics and Weights

### 701 — Software Engineering (weight total: 20)

| Objective | Title | Weight |
|-----------|-------|--------|
| 701.1 | Modern Software Development | 6 |
| 701.2 | Standard Components and Platforms for Software | 3 |
| 701.3 | Source Code Management (Git) | 6 |
| 701.4 | Continuous Integration and Continuous Delivery | 3 |
| 701.5 | Software Composition, Licensing and Open Source | 2 |

### 702 — Application Container (weight total: 13)

| Objective | Title | Weight |
|-----------|-------|--------|
| 702.1 | Application Container Management | 5 |
| 702.2 | Container Orchestration (Compose) | 3 |
| 702.3 | Container Image Building | 5 |

### 703 — Kubernetes (weight total: 13)

| Objective | Title | Weight |
|-----------|-------|--------|
| 703.1 | Kubernetes Architecture and Usage | 4 |
| 703.2 | Basic Kubernetes Operations | 7 |
| 703.3 | Kubernetes Package Management (Helm) | 2 |

### 704 — Security and Observability (weight total: 14)

| Objective | Title | Weight |
|-----------|-------|--------|
| 704.1 | Cloud Native Security | 4 |
| 704.2 | Prometheus Monitoring | 6 |
| 704.3 | Log Management and Analysis | 2 |
| 704.4 | Tracing | 2 |

---

## Topic Priority by Weight

```
703.2 Basic Kubernetes Operations        ████████████████████ 7
701.1 Modern Software Development        ████████████████████ 6
701.3 Source Code Management (Git)       ████████████████████ 6
704.2 Prometheus Monitoring              ████████████████████ 6
702.1 Container Management               ███████████████ 5
702.3 Container Image Building           ███████████████ 5
703.1 Kubernetes Architecture            ████████████ 4
704.1 Cloud Native Security              ████████████ 4
701.2 Standard Platforms                 █████████ 3
701.4 CI/CD                              █████████ 3
702.2 Container Orchestration (Compose)  █████████ 3
701.5 Licensing & Open Source            ██████ 2
703.3 Helm Package Management            ██████ 2
704.3 Log Management                     ██████ 2
704.4 Tracing                            ██████ 2
```

**Top priorities:** 703.2 Kubernetes ops, 701.1/701.3 software + Git, 704.2 Prometheus, 702.1/702.3 containers.

---

## Tools Required

| Tool | Install on Kali |
|------|----------------|
| `git` | Pre-installed |
| `docker` | Pre-installed (may need start: `sudo systemctl start docker`) |
| `docker compose` | Pre-installed |
| `podman` | `sudo apt install podman` |
| `kubectl` | `sudo apt install kubectl` |
| `k3s` (lightweight K8s) | `curl -sfL https://get.k3s.io \| sh -` |
| `helm` | `sudo apt install helm` |
| `python3` | Pre-installed |
| Prometheus | Docker image: `prom/prometheus` |
| Grafana | Docker image: `grafana/grafana` |
| Node Exporter | Docker image: `prom/node-exporter` |

---

## Quick Start

```bash
# Clone and navigate
git clone https://github.com/triplom/lpic3-study-lab.git
cd lpic3-study-lab/LPIC-OT-701-DevOps

# Start Docker (Kali)
sudo systemctl start docker
sudo usermod -aG docker $USER && newgrp docker

# Install k3s (lightweight Kubernetes for labs)
curl -sfL https://get.k3s.io | sh -
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config

# Verify tools
git --version
docker --version
kubectl version --client
helm version
```

---

## Directory Structure

```
LPIC-OT-701-DevOps/
├── README.md                          ← This file
├── study-plan/
│   └── README.md                      ← 10-week week-by-week plan
├── exam-objectives/
│   ├── 701-software-engineering.md    ← Topics 701.1–701.5
│   ├── 702-application-container.md   ← Topics 702.1–702.3
│   ├── 703-kubernetes.md              ← Topics 703.1–703.3
│   └── 704-security-observability.md  ← Topics 704.1–704.4
├── cheatsheets/
│   ├── git-commands.md
│   ├── docker-podman-commands.md
│   ├── kubectl-commands.md
│   ├── prometheus-promql.md
│   └── exam-tips-701.md
├── resources/
│   ├── courses.md
│   ├── official.md
│   └── practice-tests.md
└── labs/
    └── README.md                      ← 7 hands-on labs
```

---

## Girus Warm-Up Labs

Run these Girus exercises before the hands-on labs to build practical skills.

```bash
# Docker fundamentals — Topic 702.1
girus lab start docker-fundamentos

# Container management — Topic 702.1
girus lab start docker-gerenciamento-containers

# Docker networking — Topic 702.1
girus lab start docker-fundamentos-redes

# Docker Compose — Topic 702.2
girus lab start docker-compose

# Kubernetes fundamentals — Topic 703.1
girus lab start kubernetes-fundamentos

# Kubernetes deployments — Topic 703.2
girus lab start kubernetes-deployments

# Kubernetes ConfigMaps and Secrets — Topic 703.2
girus lab start kubernetes-configmaps-secrets

# Open browser
xdg-open http://localhost:8000
```

See [labs/girus-warmups.md](./labs/girus-warmups.md) for full guided exercises with expected outputs and validation checklists.

---

## Recommended Study Order

1. **Topic 701.3** (Git, weight 6) — foundation for everything else
2. **Topic 702.1 + 702.3** (Docker/Podman + image building, weight 10 combined)
3. **Topic 702.2** (Docker Compose, weight 3)
4. **Topic 703.1 + 703.2** (Kubernetes architecture + operations, weight 11 combined)
5. **Topic 703.3** (Helm, weight 2)
6. **Topic 704.2** (Prometheus/PromQL, weight 6)
7. **Topic 701.1** (Modern software development concepts, weight 6)
8. **Topic 704.1** (Cloud native security, weight 4)
9. **Topics 701.2, 701.4, 701.5, 704.3, 704.4** (remaining, lower weights)
