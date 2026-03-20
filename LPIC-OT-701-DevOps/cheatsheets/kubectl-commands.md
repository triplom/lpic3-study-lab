# kubectl Commands Cheatsheet

**LPI 701-200 DevOps Tools Engineer — Objective 703**

---

## Context & Config

```bash
kubectl config current-context             # Show current context
kubectl config get-contexts                # List all contexts
kubectl config use-context my-context      # Switch context
kubectl config set-context --current --namespace=myapp  # Set default namespace
kubectl config view                        # View kubeconfig

# Use specific kubeconfig
kubectl --kubeconfig=/path/to/config get pods
KUBECONFIG=/path/to/config kubectl get pods
```

---

## Core kubectl Patterns

```bash
kubectl [command] [resource] [name] [flags]

# Common commands:
get, describe, apply, create, delete, edit, patch,
logs, exec, port-forward, rollout, scale, label,
annotate, top, explain, run, expose, cp
```

---

## Get / Describe

```bash
# Get (list)
kubectl get pods
kubectl get pods -n kube-system         # Specific namespace
kubectl get pods -A                     # All namespaces
kubectl get pods -o wide                # Extra columns (node, IP)
kubectl get pods -o yaml                # Full YAML
kubectl get pods -o json                # JSON
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get pods -l app=web             # Label selector
kubectl get pods --field-selector status.phase=Running
kubectl get all                         # Pods, svc, deploy, rs
kubectl get all -n myapp

# Describe (detailed info, events)
kubectl describe pod mypod
kubectl describe node mynode
kubectl describe deployment myapp
kubectl describe svc mysvc
kubectl describe pvc mypvc

# Explain (field documentation)
kubectl explain pod
kubectl explain pod.spec.containers
kubectl explain deployment.spec.strategy
kubectl explain --recursive pod.spec
```

---

## Apply / Create / Delete

```bash
# Apply (create or update — idempotent)
kubectl apply -f manifest.yaml
kubectl apply -f ./k8s/                  # Apply directory
kubectl apply -f https://url/manifest.yaml
kubectl apply -k ./kustomize-dir/        # Kustomize

# Create (fail if exists)
kubectl create -f manifest.yaml

# Imperative create
kubectl create deployment nginx --image=nginx
kubectl create deployment nginx --image=nginx --replicas=3
kubectl create service clusterip mysvc --tcp=80:8080
kubectl create namespace myapp
kubectl create configmap myconfig --from-literal=key=value --from-literal=key2=val2
kubectl create configmap myconfig --from-file=config.yaml
kubectl create secret generic mysecret --from-literal=password=secret
kubectl create secret tls mytls --cert=tls.crt --key=tls.key
kubectl create secret docker-registry regcred \
  --docker-server=ghcr.io --docker-username=user --docker-password=token

# Delete
kubectl delete -f manifest.yaml
kubectl delete pod mypod
kubectl delete pod mypod --grace-period=0 --force    # Force delete
kubectl delete pods -l app=web                       # By label
kubectl delete all -l app=web
kubectl delete namespace myapp                       # Deletes all resources in NS!
```

---

## Pods

```bash
# Create / run
kubectl run mypod --image=nginx
kubectl run mypod --image=nginx --env="VAR=value"
kubectl run mypod --image=busybox --command -- sh -c "sleep 3600"

# Generate YAML without applying
kubectl run mypod --image=nginx --dry-run=client -o yaml > pod.yaml

# Logs
kubectl logs mypod
kubectl logs mypod -c mycontainer        # Multi-container pod
kubectl logs -f mypod                    # Follow
kubectl logs --previous mypod            # Previous (crashed) container
kubectl logs --tail=50 mypod

# Exec
kubectl exec -it mypod -- bash
kubectl exec -it mypod -c mycontainer -- bash
kubectl exec mypod -- env

# Copy files
kubectl cp mypod:/etc/nginx/nginx.conf ./nginx.conf
kubectl cp ./file.txt mypod:/tmp/

# Port forward
kubectl port-forward pod/mypod 8080:80
kubectl port-forward pod/mypod 8080:80 --address 0.0.0.0

# Pod status
kubectl get pod mypod -o jsonpath='{.status.phase}'
```

---

## Deployments

```bash
# Create
kubectl create deployment myapp --image=nginx --replicas=3

# Scale
kubectl scale deployment myapp --replicas=5

# Update image (rolling update)
kubectl set image deployment/myapp nginx=nginx:1.26
kubectl set image deployment/myapp *=myapp:v2.0     # All containers

# Rollout
kubectl rollout status deployment/myapp
kubectl rollout history deployment/myapp
kubectl rollout undo deployment/myapp               # Rollback to previous
kubectl rollout undo deployment/myapp --to-revision=3
kubectl rollout pause deployment/myapp
kubectl rollout resume deployment/myapp
kubectl rollout restart deployment/myapp            # Rolling restart

# Autoscale
kubectl autoscale deployment myapp --min=2 --max=10 --cpu-percent=80
kubectl get hpa

# Edit
kubectl edit deployment myapp
```

---

## Services

```bash
# Create
kubectl expose deployment myapp --port=80 --target-port=8080 --type=ClusterIP
kubectl expose deployment myapp --port=80 --type=NodePort
kubectl expose pod mypod --port=80 --type=ClusterIP --name=mypod-svc

# List
kubectl get svc
kubectl get endpoints mysvc

# Port forward service
kubectl port-forward svc/mysvc 8080:80

# NodePort access
kubectl get svc myapp -o jsonpath='{.spec.ports[0].nodePort}'
# Access via: http://<NodeIP>:<NodePort>
```

---

## ConfigMaps

```bash
# Create
kubectl create configmap myconfig \
  --from-literal=key=value \
  --from-file=config.yaml \
  --from-env-file=.env

kubectl get configmap
kubectl get cm
kubectl describe cm myconfig
kubectl get cm myconfig -o yaml

# Edit
kubectl edit cm myconfig
```

---

## Secrets

```bash
# Create
kubectl create secret generic mysecret --from-literal=password=secret
kubectl create secret tls mytls --cert=tls.crt --key=tls.key
kubectl create secret docker-registry regcred \
  --docker-server=ghcr.io --docker-username=user --docker-password=token

kubectl get secret
kubectl describe secret mysecret

# Decode value
kubectl get secret mysecret -o jsonpath='{.data.password}' | base64 -d
```

---

## Persistent Storage

```bash
kubectl get pv                      # PersistentVolumes (cluster-wide)
kubectl get pvc                     # PersistentVolumeClaims (namespaced)
kubectl get storageclass

kubectl describe pvc mypvc
kubectl describe pv mypv

# Delete PVC (data may be lost depending on reclaim policy!)
kubectl delete pvc mypvc
```

---

## Namespaces

```bash
kubectl get namespaces
kubectl get ns
kubectl create namespace myapp
kubectl delete namespace myapp     # Deletes all resources within!

# Run command in namespace
kubectl get pods -n myapp
kubectl apply -f manifest.yaml -n myapp

# Set default namespace
kubectl config set-context --current --namespace=myapp
```

---

## Labels & Annotations

```bash
# Labels
kubectl label pod mypod env=production
kubectl label pod mypod env=staging --overwrite
kubectl label pod mypod env-                    # Remove label

kubectl get pods -l app=myapp
kubectl get pods -l 'app in (myapp,otherapp)'
kubectl get pods -l 'env!=production'
kubectl get pods -l 'app=myapp,env=production'  # AND

# Annotations
kubectl annotate pod mypod description="My test pod"
kubectl annotate pod mypod description-          # Remove
```

---

## Node Management

```bash
kubectl get nodes
kubectl get nodes -o wide
kubectl describe node mynode

kubectl cordon mynode                  # Prevent scheduling
kubectl uncordon mynode                # Allow scheduling
kubectl drain mynode \
  --ignore-daemonsets \
  --delete-emptydir-data              # Evict pods before maintenance

kubectl label node mynode disktype=ssd
kubectl taint node mynode key=value:NoSchedule
kubectl taint node mynode key:NoSchedule-       # Remove taint
```

---

## Resource Usage

```bash
kubectl top nodes                      # Node CPU/memory
kubectl top pods                       # Pod CPU/memory
kubectl top pods -n kube-system
kubectl top pods --sort-by=cpu
kubectl top pods --sort-by=memory
```

---

## Edit & Patch

```bash
# Edit (opens in $EDITOR)
kubectl edit pod mypod
kubectl edit deployment myapp
kubectl edit svc mysvc

# Patch (JSON/strategic merge)
kubectl patch deployment myapp -p '{"spec":{"replicas":5}}'
kubectl patch svc mysvc -p '{"spec":{"type":"NodePort"}}'

# JSON patch
kubectl patch pod mypod --type=json \
  -p='[{"op":"replace","path":"/spec/containers/0/image","value":"nginx:1.26"}]'
```

---

## Helm Commands

```bash
# Repos
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm repo list
helm repo remove bitnami

# Search
helm search repo nginx
helm search repo nginx --versions
helm search hub nginx               # Artifact Hub

# Install
helm install myrelease bitnami/nginx
helm install myrelease bitnami/nginx --set replicaCount=3
helm install myrelease bitnami/nginx -f values.yaml
helm install myrelease bitnami/nginx -n myapp --create-namespace
helm install myrelease bitnami/nginx --version 15.1.0
helm install myrelease ./mychart    # Local chart
helm install myrelease bitnami/nginx --dry-run   # Dry run

# Upgrade
helm upgrade myrelease bitnami/nginx
helm upgrade myrelease bitnami/nginx --set replicaCount=5
helm upgrade --install myrelease bitnami/nginx  # Install or upgrade

# Rollback
helm rollback myrelease             # Previous revision
helm rollback myrelease 2           # Specific revision

# Info
helm list
helm list -A                        # All namespaces
helm status myrelease
helm history myrelease
helm get values myrelease
helm get manifest myrelease

# Uninstall
helm uninstall myrelease
helm uninstall myrelease -n myapp

# Template (render without installing)
helm template myrelease bitnami/nginx
helm template myrelease ./mychart -f values.yaml
```

---

## Common YAML Manifests

### Pod
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
  labels:
    app: myapp
spec:
  containers:
    - name: app
      image: nginx:1.25
      ports:
        - containerPort: 80
      resources:
        requests: { memory: "64Mi", cpu: "100m" }
        limits: { memory: "128Mi", cpu: "200m" }
```

### Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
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
```

### Service (ClusterIP)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-svc
spec:
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 80
```

### Service (NodePort)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-svc
spec:
  type: NodePort
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

### ConfigMap
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: myconfig
data:
  key: value
  config.yaml: |
    setting: true
```

### Secret
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
stringData:           # Plain text (auto base64'd)
  password: secret123
```

### PersistentVolumeClaim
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
```

### Ingress
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
spec:
  ingressClassName: nginx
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
```

---

## Access Modes Reference

| Mode | Short | Description |
|------|-------|-------------|
| ReadWriteOnce | RWO | One node, read+write |
| ReadOnlyMany | ROX | Many nodes, read only |
| ReadWriteMany | RWX | Many nodes, read+write |
| ReadWriteOncePod | RWOP | One pod, read+write |

---

## Service Types Reference

| Type | Description | Access |
|------|-------------|--------|
| ClusterIP | Internal cluster IP | Cluster only |
| NodePort | Node IP + static port (30000-32767) | NodeIP:port |
| LoadBalancer | Cloud LB with external IP | External |
| ExternalName | CNAME alias | DNS |

---

## Useful kubectl Flags

```bash
-n, --namespace     # Namespace
-A, --all-namespaces # All namespaces
-o wide             # Extra output columns
-o yaml             # YAML output
-o json             # JSON output
-o jsonpath         # JSONPath expression
-o name             # Just resource names
-l, --selector      # Label selector
--field-selector    # Field selector
--dry-run=client    # Simulate (don't apply)
--force             # Force operation
--grace-period=0    # No graceful termination
-f, --filename      # Input file
-k, --kustomize     # Kustomize dir
--watch, -w         # Watch for changes
```
