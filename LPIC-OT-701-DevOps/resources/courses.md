# Courses & Training Resources

**LPI 701-200 DevOps Tools Engineer**

---

## LPI Official / Partner Resources

| Resource | Type | Cost | Link |
|----------|------|------|------|
| LPI Exam 701 Objectives | Official objectives | Free | https://www.lpi.org/our-certifications/exam-701-objectives/ |
| LPI Learning Materials | Marketplace | Varies | https://learning.lpi.org |
| LPI Practice Exams | Official mock exams | Paid | https://www.lpi.org |

---

## Online Learning Platforms

### Udemy

| Course | Coverage | Notes |
|--------|----------|-------|
| **DevOps Beginners to Advanced** (Mumshad Mannambeth) | Docker, K8s, CI/CD | Highly rated |
| **Docker and Kubernetes: The Complete Guide** (Stephen Grider) | Docker, K8s | Practical projects |
| **Kubernetes for the Absolute Beginners** (Mumshad Mannambeth) | K8s fundamentals | KodeKloud quality |
| **Docker Mastery with K8s + Swarm** (Bret Fisher) | Docker deep dive | Docker Captain |
| **Git Complete** (Jason Taylor) | Git comprehensive | Good Git coverage |
| **Prometheus Monitoring** | Prometheus, PromQL, Grafana | Covers 704.2 |

> Udemy courses frequently go on sale for ~$10–20. Do not pay full price.

### KodeKloud

Interactive browser-based labs — excellent for hands-on practice:

| Course | Topic | Cost |
|--------|-------|------|
| **Docker Training Course for Beginners** | Docker | Free |
| **Kubernetes for Beginners** | K8s fundamentals | Free |
| **Certified Kubernetes Administrator (CKA)** | K8s advanced | Paid |
| **Git for Beginners** | Git | Free |
| **Helm Charts** | Helm | Paid |
| **Prometheus Certified Associate** | Prometheus | Paid |

URL: https://kodekloud.com

### Linux Foundation Training

| Course | Code | Relevance |
|--------|------|-----------|
| **Introduction to DevOps and Site Reliability Engineering** | LFS162 | DevOps concepts |
| **DevOps and SRE Fundamentals** | LFS261 | CI/CD, monitoring |
| **Introduction to Kubernetes** | LFS158 | Free |
| **Kubernetes Fundamentals** | LFD459 | Paid |
| **Prometheus: Getting Started** | LFS241 | Prometheus |

URL: https://training.linuxfoundation.org

### Pluralsight

| Path | Topics |
|------|--------|
| **Docker and Kubernetes: The Big Picture** | Overview |
| **Kubernetes Getting Started** | K8s fundamentals |
| **Monitoring Kubernetes with Prometheus** | 704.2 |
| **GitFlow: A GitFlow Workflow** | Git workflows |

---

## Free Resources

### YouTube Channels

| Channel | Content |
|---------|---------|
| **TechWorld with Nana** | Docker, K8s, DevOps tools — excellent beginner-friendly |
| **KodeKloud** | Kubernetes, Docker, CI/CD labs |
| **That DevOps Guy** | Docker, K8s, monitoring |
| **NetworkChuck** | Docker, K8s intro (beginner) |
| **Fireship** | Short concept explainers |
| **DevOps Toolkit** | Advanced K8s, GitOps, Helm |

### Free Books / Guides

| Resource | Topic | URL |
|----------|-------|-----|
| **Pro Git** (Scott Chacon) | Complete Git reference | https://git-scm.com/book |
| **The Kubernetes Book** (excerpt) | K8s intro | https://kubernetes.io/docs |
| **Docker Documentation** | Docker reference | https://docs.docker.com |
| **Prometheus Documentation** | Complete Prometheus | https://prometheus.io/docs |
| **Helm Documentation** | Helm reference | https://helm.sh/docs |

---

## Topic-by-Topic Course Mapping

### 701: Software Engineering

| Objective | Recommended Resource |
|-----------|---------------------|
| 701.1 Modern Software Development | "DevOps Beginners to Advanced" (Udemy) |
| 701.2 Standard Components | "Introduction to DevOps" (LFS162) |
| 701.3 Git / SCM | "Git Complete" (Udemy) or Pro Git book |
| 701.4 CI/CD | "DevOps and SRE Fundamentals" (LFS261) |
| 701.5 Licensing / SBOM | LPI objectives + SPDX/CycloneDX docs |

### 702: Application Container

| Objective | Recommended Resource |
|-----------|---------------------|
| 702.1 Container Management | "Docker Mastery" (Udemy) + KodeKloud Docker |
| 702.2 Docker Compose | Docker official docs compose guide |
| 702.3 Image Building | "Docker and K8s: Complete Guide" (Udemy) |

### 703: Kubernetes

| Objective | Recommended Resource |
|-----------|---------------------|
| 703.1 K8s Architecture | TechWorld with Nana: Kubernetes Tutorial |
| 703.2 Basic K8s Operations | KodeKloud "Kubernetes for Beginners" (free!) |
| 703.3 Helm | Helm official docs + "Helm Charts" (KodeKloud) |

### 704: Security and Observability

| Objective | Recommended Resource |
|-----------|---------------------|
| 704.1 Cloud Native Security | OWASP Top 10 docs, CVE/CVSS NVD site |
| 704.2 Prometheus | Prometheus docs + "Monitoring K8s with Prometheus" |
| 704.3 Log Management | Elastic docs, Grafana Loki docs |
| 704.4 Tracing | OpenTelemetry docs + Jaeger docs |

---

## Lab Environment Setup (Kali Linux)

```bash
# Docker (likely pre-installed)
docker --version
docker compose version

# Podman
sudo apt install podman

# kubectl
sudo apt install kubectl

# k3s (lightweight K8s)
curl -sfL https://get.k3s.io | sh -
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml

# Helm
sudo apt install helm
# or
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Trivy (image scanner)
sudo apt install trivy

# Git (pre-installed)
git --version
```

---

## Practice Lab Platforms

| Platform | Type | Cost | Best For |
|----------|------|------|---------|
| **KodeKloud Play with K8s** | Browser K8s lab | Free (limited) | K8s fundamentals |
| **Play with Docker** | Browser Docker lab | Free | Docker hands-on |
| **Killercoda** | Browser lab scenarios | Free tier | K8s, Linux scenarios |
| **Katacoda** (archived) | Browser scenarios | Free | Historical reference |
| **Local k3s** | Full local cluster | Free | Best for exam prep |

---

## Study Schedule Recommendation

| Week | Topics | Resources |
|------|--------|-----------|
| 1–2 | Git deep dive (701.3) | Pro Git book + labs |
| 3–4 | Docker (702.1, 702.3) | Docker Mastery course |
| 5 | Docker Compose (702.2) | Docker docs + compose labs |
| 6–7 | Kubernetes (703.1, 703.2) | KodeKloud K8s + kubectl labs |
| 8 | Helm + DevOps concepts (703.3, 701.1–701.4) | Helm docs + LFS162 |
| 9 | Prometheus + security (704.1, 704.2) | Prometheus docs + labs |
| 10 | Logging + tracing + review (704.3, 704.4) | Grafana Loki docs + practice |
