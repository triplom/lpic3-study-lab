# Topic 703: Kubernetes

**Weight: 13 | Exam: 701-200 (LPI DevOps Tools Engineer)**

---

## Table of Contents

- [703.1 Kubernetes Architecture and Usage (Weight: 4)](#7031-kubernetes-architecture-and-usage)
- [703.2 Basic Kubernetes Operations (Weight: 7)](#7032-basic-kubernetes-operations)
- [703.3 Kubernetes Package Management with Helm (Weight: 2)](#7033-kubernetes-package-management-with-helm)

---

## 703.1 Kubernetes Architecture and Usage

**Weight: 4**

### Key Knowledge Areas
- Understand Kubernetes architecture and components
- Understand node types and their roles
- Understand `kubeconfig` and context management
- Know Kubernetes resource types and their purposes

---

### Kubernetes Overview

Kubernetes (K8s) is an open-source container orchestration system for automating deployment, scaling, and management of containerized applications. Originally from Google, now a CNCF project.

**Core principles:**
- Declarative configuration: desired state defined in YAML
- Self-healing: auto-restarts failed containers
- Horizontal scaling: easily scale workloads
- Service discovery and load balancing
- Rolling updates and rollbacks

---

### Cluster Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                        Control Plane                          │
│                                                               │
│  ┌──────────────┐  ┌───────────────┐  ┌─────────────────┐   │
│  │  API Server  │  │  Controller   │  │   Scheduler     │   │
│  │ (kube-apiserver)│  │  Manager    │  │ (kube-scheduler)│   │
│  └──────┬───────┘  └───────────────┘  └─────────────────┘   │
│         │                                                     │
│  ┌──────▼───────┐  ┌───────────────┐                        │
│  │     etcd     │  │  Cloud        │                        │
│  │ (key-value)  │  │  Controller   │                        │
│  └──────────────┘  └───────────────┘                        │
└───────────────────────────────────────────────────────────────┘
         │ (API calls)
┌────────▼──────────────────────────────────────────────────────┐
│                         Worker Nodes                          │
│                                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │   kubelet    │  │  kube-proxy  │  │  Container       │   │
│  │ (node agent) │  │  (iptables)  │  │  Runtime (CRI)   │   │
│  └──────────────┘  └──────────────┘  └──────────────────┘   │
│                                                               │
│  ┌───────────────────────────────────────────────────────┐   │
│  │                        Pods                           │   │
│  │   ┌──────────────┐    ┌──────────────────────────┐   │   │
│  │   │  Container   │    │  Container               │   │   │
│  │   └──────────────┘    └──────────────────────────┘   │   │
│  └───────────────────────────────────────────────────────┘   │
└───────────────────────────────────────────────────────────────┘
```

---

### Control Plane Components

| Component | Description |
|-----------|-------------|
| **kube-apiserver** | REST API gateway; all operations go through it; validates and processes requests |
| **etcd** | Distributed key-value store; stores all cluster state; source of truth |
| **kube-controller-manager** | Runs controllers (ReplicaSet, Deployment, Node, Service controllers, etc.) |
| **kube-scheduler** | Assigns pods to nodes based on resource requirements, constraints, affinity |
| **cloud-controller-manager** | Integrates with cloud provider APIs (AWS, GCP, Azure) |

**etcd key facts:**
- Only component that persists state
- Uses Raft consensus algorithm for HA
- All other components are stateless
- Default port: 2379 (client), 2380 (peer)

---

### Worker Node Components

| Component | Description |
|-----------|-------------|
| **kubelet** | Node agent; ensures containers run in pods; reports node/pod status |
| **kube-proxy** | Network proxy; maintains network rules (iptables/ipvs); enables Service communication |
| **Container Runtime** | Runs containers: containerd, CRI-O, Docker (via cri-dockerd) |

**Container Runtime Interface (CRI):** Standard API between kubelet and container runtime.

---

### Kubernetes Resource Types

| Resource | Short | Description |
|----------|-------|-------------|
| **Pod** | po | Smallest deployable unit; one or more containers |
| **ReplicaSet** | rs | Ensures N pod replicas are running |
| **Deployment** | deploy | Manages ReplicaSets; rolling updates, rollbacks |
| **StatefulSet** | sts | Ordered, stable pod identity (databases) |
| **DaemonSet** | ds | One pod per node (log agents, monitoring) |
| **Job** | | Run-to-completion task |
| **CronJob** | cj | Scheduled Job (cron syntax) |
| **Service** | svc | Stable network endpoint for pods |
| **Ingress** | ing | HTTP/HTTPS routing rules |
| **ConfigMap** | cm | Non-sensitive configuration data |
| **Secret** | | Sensitive data (base64 encoded) |
| **PersistentVolume** | pv | Cluster-level storage resource |
| **PersistentVolumeClaim** | pvc | User request for storage |
| **StorageClass** | sc | Dynamic storage provisioning |
| **Namespace** | ns | Virtual cluster for resource isolation |
| **ServiceAccount** | sa | Identity for pods |
| **Node** | no | Worker machine |

---

### kubeconfig and Context Management

**Config file location:** `~/.kube/config`

**Structure:**
```yaml
apiVersion: v1
kind: Config
clusters:
  - name: my-cluster
    cluster:
      server: https://k8s.example.com:6443
      certificate-authority-data: <base64-ca>
users:
  - name: admin
    user:
      client-certificate-data: <base64-cert>
      client-key-data: <base64-key>
contexts:
  - name: my-context
    context:
      cluster: my-cluster
      user: admin
      namespace: default
current-context: my-context
```

**Context commands:**
```bash
# View current context
kubectl config current-context

# List all contexts
kubectl config get-contexts

# Switch context
kubectl config use-context my-context

# Set default namespace for context
kubectl config set-context --current --namespace=myapp

# View full config
kubectl config view

# View merged config (multiple kubeconfigs)
KUBECONFIG=~/.kube/config:~/other/config kubectl config view --merge --flatten

# Use different kubeconfig file
kubectl --kubeconfig=/path/to/config get pods
KUBECONFIG=/path/to/config kubectl get pods
```

---

### Local Kubernetes: k3s

**k3s** is a lightweight, certified Kubernetes distribution ideal for development on Kali Linux:

```bash
# Install k3s (single-node cluster)
curl -sfL https://get.k3s.io | sh -

# kubeconfig location
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
sudo chmod 644 /etc/rancher/k3s/k3s.yaml

# Check cluster
kubectl get nodes

# Uninstall
/usr/local/bin/k3s-uninstall.sh
```

---

## 703.2 Basic Kubernetes Operations

**Weight: 7** ← Highest weight in topic 703

### Key Knowledge Areas
- Use `kubectl` to manage all resource types
- Write YAML manifests for core resources
- Deploy and manage workloads
- Expose applications with Services and Ingress
- Use ConfigMaps and Secrets
- Manage persistent storage

---

### kubectl Command Structure

```bash
kubectl [command] [resource-type] [name] [flags]

# Commands: get, describe, apply, create, delete, edit, logs, exec, port-forward, rollout, scale, patch, label, annotate, top, explain
```

---

### Essential kubectl Commands

#### Get / Describe / Explain

```bash
# List resources
kubectl get pods
kubectl get pods -n kube-system            # Specific namespace
kubectl get pods -A                        # All namespaces
kubectl get pods -o wide                   # Extra info (node, IP)
kubectl get pods -o yaml                   # Full YAML output
kubectl get pods -o json                   # JSON output
kubectl get pods -l app=web                # Label selector
kubectl get pods --field-selector status.phase=Running
kubectl get all                            # Pods, services, deployments, etc.

# Describe (human-readable detail)
kubectl describe pod mypod
kubectl describe node mynode
kubectl describe service mysvc

# Explain resource fields
kubectl explain pod
kubectl explain pod.spec.containers
kubectl explain deployment.spec.strategy
```

#### Create / Apply / Delete

```bash
# Apply manifest (create or update)
kubectl apply -f manifest.yaml
kubectl apply -f ./manifests/            # Apply directory
kubectl apply -f https://example.com/m.yaml

# Create (fails if exists; use apply instead)
kubectl create -f manifest.yaml

# Create resources imperatively
kubectl create deployment nginx --image=nginx
kubectl create service clusterip mysvc --tcp=80:8080
kubectl create namespace myapp
kubectl create configmap myconfig --from-literal=key=value
kubectl create secret generic mysecret --from-literal=password=secret

# Delete
kubectl delete -f manifest.yaml
kubectl delete pod mypod
kubectl delete pod mypod --grace-period=0 --force    # Force delete
kubectl delete pods -l app=web                       # By label
kubectl delete all -l app=web                        # All resources with label
```

#### Edit / Patch

```bash
# Open resource in editor
kubectl edit deployment myapp

# Patch (in-place update without editor)
kubectl patch deployment myapp -p '{"spec":{"replicas":5}}'
kubectl patch pod mypod --type=json \
  -p='[{"op":"replace","path":"/spec/containers/0/image","value":"nginx:1.25"}]'
```

---

### Namespaces

```bash
kubectl get namespaces
kubectl create namespace myapp
kubectl delete namespace myapp

# Set default namespace for current context
kubectl config set-context --current --namespace=myapp

# Run command in namespace
kubectl get pods -n myapp
kubectl apply -f manifest.yaml -n myapp
```

---

### Pod YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
  namespace: default
  labels:
    app: myapp
    tier: frontend
  annotations:
    description: "My test pod"
spec:
  containers:
    - name: web
      image: nginx:1.25
      ports:
        - containerPort: 80
      resources:
        requests:
          memory: "64Mi"
          cpu: "250m"
        limits:
          memory: "128Mi"
          cpu: "500m"
      env:
        - name: MY_VAR
          value: "hello"
        - name: SECRET_PASS
          valueFrom:
            secretKeyRef:
              name: mysecret
              key: password
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config
      livenessProbe:
        httpGet:
          path: /healthz
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 10
      readinessProbe:
        httpGet:
          path: /ready
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5
  volumes:
    - name: config-vol
      configMap:
        name: myconfig
  restartPolicy: Always
  serviceAccountName: default
  initContainers:
    - name: init-db
      image: busybox
      command: ['sh', '-c', 'until nc -z db 5432; do sleep 1; done']
```

```bash
# Pod commands
kubectl run mypod --image=nginx              # Imperative pod create
kubectl run mypod --image=nginx --dry-run=client -o yaml  # Generate YAML
kubectl logs mypod
kubectl logs mypod -c web                    # Specific container
kubectl logs mypod --previous               # Previous container logs
kubectl logs -f mypod                        # Follow logs
kubectl exec -it mypod -- bash
kubectl exec -it mypod -c web -- bash       # Specific container
kubectl cp mypod:/etc/nginx/nginx.conf ./nginx.conf   # Copy from pod
kubectl port-forward pod/mypod 8080:80      # Local port forward
```

---

### Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: default
  labels:
    app: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp                  # Must match template labels
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1                 # Max extra pods during update
      maxUnavailable: 1           # Max pods unavailable during update
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: app
          image: nginx:1.25
          ports:
            - containerPort: 80
          resources:
            requests:
              memory: "64Mi"
              cpu: "100m"
            limits:
              memory: "128Mi"
              cpu: "200m"
```

**Deployment commands:**
```bash
# Scaling
kubectl scale deployment myapp --replicas=5
kubectl autoscale deployment myapp --min=2 --max=10 --cpu-percent=80

# Rolling update: change image
kubectl set image deployment/myapp app=nginx:1.26

# Rollout management
kubectl rollout status deployment/myapp
kubectl rollout history deployment/myapp
kubectl rollout undo deployment/myapp                    # Rollback to previous
kubectl rollout undo deployment/myapp --to-revision=2   # Rollback to specific revision
kubectl rollout pause deployment/myapp
kubectl rollout resume deployment/myapp
kubectl rollout restart deployment/myapp                # Rolling restart
```

---

### Services

Services provide stable network access to a set of pods.

#### Service Types

| Type | Description | Access |
|------|-------------|--------|
| **ClusterIP** | Default; internal cluster IP | Within cluster only |
| **NodePort** | Exposes on each node's IP at a static port (30000-32767) | `NodeIP:NodePort` |
| **LoadBalancer** | Cloud load balancer (external IP) | External traffic |
| **ExternalName** | CNAME DNS alias to external service | DNS resolution |

#### Service YAML

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-svc
spec:
  type: ClusterIP              # ClusterIP | NodePort | LoadBalancer
  selector:
    app: myapp                 # Routes to pods with this label
  ports:
    - name: http
      port: 80                 # Service port
      targetPort: 8080         # Pod port
      protocol: TCP
```

**NodePort:**
```yaml
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080          # Optional; auto-assigned if omitted
```

**Service commands:**
```bash
kubectl get services
kubectl get svc
kubectl describe svc myapp-svc
kubectl expose deployment myapp --port=80 --target-port=8080 --type=ClusterIP
kubectl expose deployment myapp --port=80 --type=NodePort
kubectl port-forward svc/myapp-svc 8080:80    # Local port forward
```

---

### Ingress

Routes external HTTP/HTTPS traffic to Services. Requires an Ingress Controller (nginx-ingress, Traefik, etc.).

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - myapp.example.com
      secretName: myapp-tls          # TLS secret
  rules:
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: myapp-svc
                port:
                  number: 80
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-svc
                port:
                  number: 8080
```

---

### ConfigMaps

Store non-sensitive configuration data.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: myconfig
data:
  database_host: "postgres"
  database_port: "5432"
  config.yaml: |
    log_level: info
    max_connections: 100
```

**Create imperatively:**
```bash
kubectl create configmap myconfig \
  --from-literal=database_host=postgres \
  --from-literal=database_port=5432

kubectl create configmap myconfig --from-file=config.yaml

kubectl create configmap myconfig --from-env-file=.env
```

**Use in Pod:**
```yaml
spec:
  containers:
    - name: app
      # Method 1: As env vars (individual keys)
      env:
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: myconfig
              key: database_host

      # Method 2: All keys as env vars
      envFrom:
        - configMapRef:
            name: myconfig

      # Method 3: As volume (file)
      volumeMounts:
        - name: config
          mountPath: /etc/config
  volumes:
    - name: config
      configMap:
        name: myconfig
```

---

### Secrets

Store sensitive data (base64 encoded, not encrypted by default).

**Secret types:**
| Type | Use |
|------|-----|
| `Opaque` | Generic key-value pairs |
| `kubernetes.io/tls` | TLS certificate and key |
| `kubernetes.io/dockerconfigjson` | Registry credentials |
| `kubernetes.io/basic-auth` | Basic authentication |
| `kubernetes.io/ssh-auth` | SSH key |

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
data:
  password: c2VjcmV0MTIz    # base64: echo -n 'secret123' | base64
  api-key: bXlhcGlrZXk=
stringData:                  # Plain text (auto base64'd)
  username: admin
```

**Create imperatively:**
```bash
kubectl create secret generic mysecret \
  --from-literal=password=secret123 \
  --from-literal=username=admin

kubectl create secret tls mytls \
  --cert=tls.crt \
  --key=tls.key

kubectl create secret docker-registry regcred \
  --docker-server=ghcr.io \
  --docker-username=user \
  --docker-password=token
```

**Use in Pod (same as ConfigMap):**
```yaml
env:
  - name: PASSWORD
    valueFrom:
      secretKeyRef:
        name: mysecret
        key: password
envFrom:
  - secretRef:
      name: mysecret
```

```bash
# View secret value
kubectl get secret mysecret -o jsonpath='{.data.password}' | base64 -d
```

---

### Persistent Storage

#### PersistentVolume (PV) — Cluster Resource

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mypv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce          # RWO: single node R/W
    # ReadOnlyMany (ROX): multiple nodes read-only
    # ReadWriteMany (RWX): multiple nodes R/W
    # ReadWriteOncePod: single pod R/W (K8s 1.22+)
  persistentVolumeReclaimPolicy: Retain   # Retain | Delete | Recycle
  storageClassName: standard
  hostPath:                  # For local dev only
    path: /data/mypv
```

#### PersistentVolumeClaim (PVC) — User Request

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mypvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: standard
```

#### StorageClass — Dynamic Provisioning

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: rancher.io/local-path    # k3s default
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

**Use PVC in Pod:**
```yaml
spec:
  containers:
    - name: app
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: mypvc
```

**Storage commands:**
```bash
kubectl get pv
kubectl get pvc
kubectl get storageclass
kubectl describe pvc mypvc
```

---

### Labels and Selectors

```bash
# Add label
kubectl label pod mypod env=production

# Remove label
kubectl label pod mypod env-

# Update existing label
kubectl label pod mypod env=staging --overwrite

# Select by label
kubectl get pods -l app=myapp
kubectl get pods -l 'app in (myapp,otherapp)'
kubectl get pods -l 'env!=production'
kubectl get pods -l 'app=myapp,env=production'  # AND

# Annotations (non-identifying metadata)
kubectl annotate pod mypod description="My pod"
```

---

### Workload Resources (Awareness)

**DaemonSet** — runs one pod per node:
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-agent
spec:
  selector:
    matchLabels:
      app: log-agent
  template:
    metadata:
      labels:
        app: log-agent
    spec:
      containers:
        - name: fluentd
          image: fluentd:latest
```

**StatefulSet** — ordered, stable identity:
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 3
  # Pods named: postgres-0, postgres-1, postgres-2
  # Each gets dedicated PVC from volumeClaimTemplates
```

**Job:**
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: myjob
spec:
  completions: 1
  parallelism: 1
  template:
    spec:
      containers:
        - name: worker
          image: busybox
          command: ["sh", "-c", "echo done"]
      restartPolicy: Never
```

**CronJob:**
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: mycronjob
spec:
  schedule: "*/5 * * * *"    # Every 5 minutes
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: job
              image: busybox
              command: ["sh", "-c", "date"]
          restartPolicy: OnFailure
```

---

### Resource Limits and Requests

```yaml
resources:
  requests:           # Minimum guaranteed; used by scheduler
    memory: "64Mi"
    cpu: "100m"       # 100 millicores = 0.1 CPU
  limits:             # Maximum allowed; enforced by runtime
    memory: "128Mi"
    cpu: "500m"       # 500 millicores = 0.5 CPU
```

```bash
# View resource usage
kubectl top nodes
kubectl top pods
kubectl top pods -n kube-system
```

---

### Node Management

```bash
kubectl get nodes
kubectl get nodes -o wide
kubectl describe node mynode

# Cordon — prevent new pod scheduling
kubectl cordon mynode

# Uncordon — allow scheduling again
kubectl uncordon mynode

# Drain — safely evict pods before maintenance
kubectl drain mynode --ignore-daemonsets --delete-emptydir-data

# Label node
kubectl label node mynode disktype=ssd
```

---

## 703.3 Kubernetes Package Management with Helm

**Weight: 2**

### Key Knowledge Areas
- Understand Helm charts and releases
- Install, upgrade, and uninstall Helm releases
- Use `values.yaml` to customize deployments
- Manage Helm repositories

---

### Helm Overview

Helm is the Kubernetes package manager. It uses **charts** (packages of pre-configured K8s resources) to install applications.

**Install Helm on Kali:**
```bash
sudo apt install helm
# or
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

**Core concepts:**
| Term | Description |
|------|-------------|
| **Chart** | Package of K8s templates + metadata |
| **Release** | Instance of a chart installed in cluster |
| **Repository** | Collection of charts (like apt repos) |
| **values.yaml** | Default configuration values for chart |
| **Revision** | Version of a release (increments on upgrade) |

---

### Helm Chart Structure

```
mychart/
├── Chart.yaml           # Chart metadata (name, version, description)
├── values.yaml          # Default values
├── templates/           # Kubernetes manifest templates
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl     # Named templates (partials)
│   └── NOTES.txt        # Post-install notes
├── charts/              # Chart dependencies
└── .helmignore
```

**Chart.yaml:**
```yaml
apiVersion: v2
name: mychart
description: My application chart
type: application         # application | library
version: 0.1.0            # Chart version
appVersion: "1.0.0"       # App version
dependencies:
  - name: postgresql
    version: "13.x.x"
    repository: "https://charts.bitnami.com/bitnami"
```

---

### Helm Repository Commands

```bash
# Add repository
helm repo add stable https://charts.helm.sh/stable
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Update repositories
helm repo update

# List repositories
helm repo list

# Remove repository
helm repo remove bitnami

# Search for charts
helm search repo nginx
helm search repo nginx --versions     # Show all versions
helm search hub nginx                 # Search Artifact Hub
```

---

### Helm Install / Upgrade / Uninstall

```bash
# Install chart (creates release named "myrelease")
helm install myrelease bitnami/nginx

# Install with custom values
helm install myrelease bitnami/nginx --set replicaCount=3
helm install myrelease bitnami/nginx -f custom-values.yaml

# Install in specific namespace
helm install myrelease bitnami/nginx -n myapp --create-namespace

# Install specific chart version
helm install myrelease bitnami/nginx --version 15.1.0

# Install local chart
helm install myrelease ./mychart

# Dry run (render templates without installing)
helm install myrelease bitnami/nginx --dry-run

# Render templates locally (no cluster needed)
helm template myrelease bitnami/nginx

# Upgrade release
helm upgrade myrelease bitnami/nginx
helm upgrade myrelease bitnami/nginx --set replicaCount=5
helm upgrade myrelease bitnami/nginx -f new-values.yaml

# Install or upgrade (idempotent)
helm upgrade --install myrelease bitnami/nginx

# Rollback
helm rollback myrelease             # Roll back to previous revision
helm rollback myrelease 2           # Roll back to revision 2

# Uninstall release
helm uninstall myrelease
helm uninstall myrelease -n myapp

# List releases
helm list
helm list -A                        # All namespaces
helm list -n myapp

# Release status
helm status myrelease

# Release history
helm history myrelease

# Get values used in release
helm get values myrelease
helm get values myrelease --all     # Including default values

# Get rendered manifests
helm get manifest myrelease
```

---

### values.yaml Customization

**Default values.yaml:**
```yaml
replicaCount: 1

image:
  repository: nginx
  tag: "1.25"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  hostname: myapp.example.com

resources:
  limits:
    cpu: 100m
    memory: 128Mi
  requests:
    cpu: 50m
    memory: 64Mi

autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 10
```

**Override at install time:**
```bash
# Inline values (highest priority)
helm install myrelease ./mychart \
  --set image.tag=1.26 \
  --set replicaCount=3 \
  --set ingress.enabled=true

# Values file
helm install myrelease ./mychart -f production-values.yaml

# Multiple values files (later files take precedence)
helm install myrelease ./mychart -f defaults.yaml -f prod-overrides.yaml
```

**Priority order (highest → lowest):**
1. `--set` flags
2. `-f values-file.yaml`
3. Chart's `values.yaml`

---

### Helm Template Functions

Templates use Go templating with Sprig functions:

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-app
  namespace: {{ .Release.Namespace }}
  labels:
    app: {{ .Chart.Name }}
    version: {{ .Chart.AppVersion | quote }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          {{- if .Values.resources }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          {{- end }}
```

---

### GitOps Tools (Awareness)

**Kustomize** — built into `kubectl`:
```bash
kubectl apply -k ./kustomize-dir/
```
Uses `kustomization.yaml` to patch/overlay manifests without templates.

**Flux CD** — GitOps operator that syncs cluster state from Git repo.

**Argo CD** — GitOps continuous delivery tool with web UI; declarative, Git-driven deployments.
