# Official Documentation Resources

**LPI 701-200 DevOps Tools Engineer**

---

## LPI Exam

| Resource | URL |
|----------|-----|
| Exam 701-200 Objectives | https://www.lpi.org/our-certifications/exam-701-objectives/ |
| LPI Certification Overview | https://www.lpi.org/our-certifications/lpic-ot-overview/ |
| LPI Candidate Guide | https://www.lpi.org/exam-preparation/exam-preparation-guide/ |

---

## Topic 701: Software Engineering

### Git

| Resource | URL |
|----------|-----|
| Official Git Documentation | https://git-scm.com/doc |
| **Pro Git Book** (free, comprehensive) | https://git-scm.com/book/en/v2 |
| Git Reference Manual | https://git-scm.com/docs |
| Git Branching Tutorial (interactive) | https://learngitbranching.js.org |

### CI/CD

| Resource | URL |
|----------|-----|
| GitHub Actions Documentation | https://docs.github.com/en/actions |
| GitLab CI/CD Documentation | https://docs.gitlab.com/ee/ci/ |
| Jenkins Documentation | https://www.jenkins.io/doc/ |
| Tekton (Cloud Native CI/CD) | https://tekton.dev/docs/ |

### Open Source & Licensing

| Resource | URL |
|----------|-----|
| SPDX License List | https://spdx.org/licenses/ |
| CycloneDX Specification | https://cyclonedx.org/specification/ |
| SPDX Specification | https://spdx.dev/specifications/ |
| OSI Open Source Licenses | https://opensource.org/licenses |
| GNU License Explanations | https://www.gnu.org/licenses/licenses.html |
| choosealicense.com | https://choosealicense.com |

---

## Topic 702: Application Container

### Docker

| Resource | URL |
|----------|-----|
| Docker Documentation | https://docs.docker.com |
| Docker CLI Reference | https://docs.docker.com/reference/cli/docker/ |
| Dockerfile Reference | https://docs.docker.com/reference/dockerfile/ |
| Docker Compose Reference | https://docs.docker.com/compose/compose-file/ |
| Docker Networking | https://docs.docker.com/network/ |
| Docker Storage | https://docs.docker.com/storage/ |
| Docker Security | https://docs.docker.com/engine/security/ |
| Docker Hub | https://hub.docker.com |

### Podman

| Resource | URL |
|----------|-----|
| Podman Documentation | https://docs.podman.io |
| Podman CLI Reference | https://docs.podman.io/en/latest/Commands.html |
| Podman Rootless Guide | https://github.com/containers/podman/blob/main/docs/tutorials/rootless_tutorial.md |

### OCI Standards

| Resource | URL |
|----------|-----|
| OCI Image Spec | https://github.com/opencontainers/image-spec |
| OCI Runtime Spec | https://github.com/opencontainers/runtime-spec |
| OCI Distribution Spec | https://github.com/opencontainers/distribution-spec |

---

## Topic 703: Kubernetes

### Core Kubernetes

| Resource | URL |
|----------|-----|
| **Kubernetes Documentation** | https://kubernetes.io/docs/home/ |
| kubectl Reference | https://kubernetes.io/docs/reference/kubectl/ |
| K8s API Reference | https://kubernetes.io/docs/reference/kubernetes-api/ |
| K8s Concepts | https://kubernetes.io/docs/concepts/ |
| K8s Tasks | https://kubernetes.io/docs/tasks/ |
| K8s Cheat Sheet (official) | https://kubernetes.io/docs/reference/kubectl/cheatsheet/ |
| Interactive K8s Tutorial | https://kubernetes.io/docs/tutorials/ |

### Workload Resources

| Resource | URL |
|----------|-----|
| Pods | https://kubernetes.io/docs/concepts/workloads/pods/ |
| Deployments | https://kubernetes.io/docs/concepts/workloads/controllers/deployment/ |
| Services | https://kubernetes.io/docs/concepts/services-networking/service/ |
| Ingress | https://kubernetes.io/docs/concepts/services-networking/ingress/ |
| StatefulSets | https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/ |
| DaemonSets | https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/ |
| Jobs | https://kubernetes.io/docs/concepts/workloads/controllers/job/ |

### Storage & Config

| Resource | URL |
|----------|-----|
| PersistentVolumes | https://kubernetes.io/docs/concepts/storage/persistent-volumes/ |
| ConfigMaps | https://kubernetes.io/docs/concepts/configuration/configmap/ |
| Secrets | https://kubernetes.io/docs/concepts/configuration/secret/ |

### Helm

| Resource | URL |
|----------|-----|
| Helm Documentation | https://helm.sh/docs/ |
| Helm Commands Reference | https://helm.sh/docs/helm/ |
| Artifact Hub (chart search) | https://artifacthub.io |
| Bitnami Charts | https://bitnami.com/stacks/helm |

### GitOps

| Resource | URL |
|----------|-----|
| Kustomize | https://kustomize.io |
| Flux CD | https://fluxcd.io/docs/ |
| Argo CD | https://argo-cd.readthedocs.io |

### Local K8s

| Resource | URL |
|----------|-----|
| k3s Documentation | https://docs.k3s.io |
| minikube | https://minikube.sigs.k8s.io/docs/ |
| kind (K8s in Docker) | https://kind.sigs.k8s.io |

---

## Topic 704: Security and Observability

### Security

| Resource | URL |
|----------|-----|
| NVD (CVE Database) | https://nvd.nist.gov |
| CVE Details | https://www.cve.org |
| CVSS Calculator | https://www.first.org/cvss/calculator/3.1 |
| OWASP Top 10 | https://owasp.org/www-project-top-ten/ |
| OWASP Cheat Sheet Series | https://cheatsheetseries.owasp.org |
| CycloneDX SBOM | https://cyclonedx.org |
| SPDX SBOM | https://spdx.dev |
| SLSA Framework | https://slsa.dev |
| Sigstore / Cosign | https://docs.sigstore.dev |

**TLS / Cryptography:**

| Resource | URL |
|----------|-----|
| Let's Encrypt Documentation | https://letsencrypt.org/docs/ |
| RFC 8446 (TLS 1.3) | https://tools.ietf.org/html/rfc8446 |
| OpenSSL Documentation | https://www.openssl.org/docs/ |

**Authentication:**

| Resource | URL |
|----------|-----|
| OAuth 2.0 RFC 6749 | https://tools.ietf.org/html/rfc6749 |
| OpenID Connect | https://openid.net/connect/ |
| JWT Introduction | https://jwt.io/introduction |
| RFC 6238 (TOTP) | https://tools.ietf.org/html/rfc6238 |

### Prometheus & Monitoring

| Resource | URL |
|----------|-----|
| **Prometheus Documentation** | https://prometheus.io/docs/ |
| PromQL Reference | https://prometheus.io/docs/prometheus/latest/querying/basics/ |
| PromQL Functions | https://prometheus.io/docs/prometheus/latest/querying/functions/ |
| Alerting Rules | https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/ |
| Recording Rules | https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/ |
| Configuration Reference | https://prometheus.io/docs/prometheus/latest/configuration/configuration/ |
| Exporters List | https://prometheus.io/docs/instrumenting/exporters/ |
| Node Exporter | https://github.com/prometheus/node_exporter |
| Blackbox Exporter | https://github.com/prometheus/blackbox_exporter |
| Grafana Documentation | https://grafana.com/docs/grafana/latest/ |
| Grafana Dashboard Library | https://grafana.com/grafana/dashboards/ |
| Thanos | https://thanos.io/tip/thanos/getting-started.md/ |

### Logging

| Resource | URL |
|----------|-----|
| Elasticsearch Documentation | https://www.elastic.co/guide/en/elasticsearch/reference/current/ |
| Logstash Documentation | https://www.elastic.co/guide/en/logstash/current/ |
| Kibana Documentation | https://www.elastic.co/guide/en/kibana/current/ |
| Filebeat Documentation | https://www.elastic.co/guide/en/beats/filebeat/current/ |
| Grafana Loki | https://grafana.com/docs/loki/latest/ |
| Fluentd Documentation | https://docs.fluentd.org |
| FluentBit Documentation | https://docs.fluentbit.io |
| Graylog Documentation | https://go2docs.graylog.org |

### Tracing

| Resource | URL |
|----------|-----|
| **OpenTelemetry Documentation** | https://opentelemetry.io/docs/ |
| OTel Specification | https://opentelemetry.io/docs/specs/otel/ |
| OTel Python SDK | https://opentelemetry-python.readthedocs.io |
| W3C TraceContext | https://www.w3.org/TR/trace-context/ |
| Jaeger Documentation | https://www.jaegertracing.io/docs/ |
| Grafana Tempo | https://grafana.com/docs/tempo/latest/ |

---

## Standards & Specifications

| Standard | Description | URL |
|----------|-------------|-----|
| OCI Image Spec | Container image format | https://github.com/opencontainers/image-spec |
| OCI Runtime Spec | Container runtime interface | https://github.com/opencontainers/runtime-spec |
| CRI (Container Runtime Interface) | K8s runtime API | https://kubernetes.io/docs/concepts/architecture/cri/ |
| CNI (Container Network Interface) | K8s networking | https://github.com/containernetworking/cni |
| CSI (Container Storage Interface) | K8s storage | https://kubernetes-csi.github.io |
| SPDX 2.3 | SBOM standard | https://spdx.github.io/spdx-spec/v2.3/ |
| CycloneDX 1.5 | SBOM standard | https://cyclonedx.org/specification/overview/ |
| RFC 6749 | OAuth 2.0 | https://tools.ietf.org/html/rfc6749 |
| RFC 6238 | TOTP | https://tools.ietf.org/html/rfc6238 |
| RFC 8446 | TLS 1.3 | https://tools.ietf.org/html/rfc8446 |
| W3C TraceContext | Distributed tracing header | https://www.w3.org/TR/trace-context/ |

---

## Community & Forums

| Community | URL |
|-----------|-----|
| CNCF Slack | https://slack.cncf.io |
| Kubernetes Slack | https://kubernetes.slack.com |
| Prometheus Users Google Group | https://groups.google.com/g/prometheus-users |
| Stack Overflow — Docker tag | https://stackoverflow.com/questions/tagged/docker |
| Stack Overflow — Kubernetes tag | https://stackoverflow.com/questions/tagged/kubernetes |
| Reddit r/devops | https://reddit.com/r/devops |
| Reddit r/kubernetes | https://reddit.com/r/kubernetes |
