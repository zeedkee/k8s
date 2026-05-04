# Phase 2 — Kubernetes Deployment on K3s

Deploy the Task Manager application (React + Express + PostgreSQL) from Phase 1 onto a 3-node K3s cluster.

## Architecture

```
                   ┌──────────────────────────────────────────────────────┐
                   │                  K3s Cluster                        │
                   │                                                      │
  Browser          │  ┌─────────────┐    ┌──────────────┐    ┌─────────┐ │
  ──────────────►  │  │  Frontend   │───►│   Backend    │───►│ Database│ │
  <VM-IP>:30080    │  │  (nginx)    │    │  (Express)   │    │ (PG 16) │ │
   NodePort 30080  │  │  2 replicas │    │  2 replicas  │    │ 1 replica│ │
                   │  └─────────────┘    └──────────────┘    └────┬────┘ │
                   │    ClusterIP          ClusterIP               │      │
                   │   frontend-svc       backend-svc          PVC 1Gi   │
                   └──────────────────────────────────────────────────────┘

  Nodes:
  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
  │ k3s-master  │  │k3s-worker-1 │  │k3s-worker-2 │
  │ control     │  │ workload    │  │ workload    │
  │ plane       │  │             │  │             │
  └─────────────┘  └─────────────┘  └─────────────┘
```

---

## Step 0 — K3s Cluster Setup

### 0.1 Install K3s on the Master Node

```bash
# SSH into k3s-master VM
ssh user@<MASTER_IP>

# Install K3s (control plane)
curl -sfL https://get.k3s.io | sh -

# Verify it is running
sudo systemctl status k3s
sudo k3s kubectl get nodes

# Get the join token (needed for workers)
sudo cat /var/lib/rancher/k3s/server/node-token
# Save this token — e.g.: K10abcdef1234567890::server:xyz789

# Get the master IP (use the private/internal IP the workers can reach)
hostname -I | awk '{print $1}'
```

### 0.2 Join Worker Nodes

Run this on **each worker VM** (`k3s-worker-1` and `k3s-worker-2`):

```bash
# SSH into the worker VM
ssh user@<WORKER_IP>

# Join the cluster — replace the placeholders
curl -sfL https://get.k3s.io | K3S_URL=https://<MASTER_IP>:6443 K3S_TOKEN=<NODE_TOKEN> sh -

# Verify the agent is running
sudo systemctl status k3s-agent
```

### 0.3 Verify the Cluster (on master)

```bash
sudo k3s kubectl get nodes
# Expected output:
# NAME           STATUS   ROLES                  AGE   VERSION
# k3s-master     Ready    control-plane,master   Xm    v1.xx.x+k3s1
# k3s-worker-1   Ready    <none>                 Xm    v1.xx.x+k3s1
# k3s-worker-2   Ready    <none>                 Xm    v1.xx.x+k3s1
```

### 0.4 Set up kubectl shortcut (optional but recommended)

```bash
# On the master, so you can use `kubectl` instead of `sudo k3s kubectl`
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
export KUBECONFIG=~/.kube/config
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc

# Test
kubectl get nodes
```

---

## Step 1 — Build and Transfer Docker Images

Since we're working in VMs without a container registry, we need to export images from the Phase 1 VM and import them into every K3s node.

### 1.1 Build Images (on the Phase 1 VM)

```bash
cd ~/task-manager   # your Phase 1 project directory

# Build both images
docker compose build

# Tag them with a clear name
docker tag task-manager-backend:latest task-manager-backend:latest
docker tag task-manager-frontend:latest task-manager-frontend:latest

# Verify
docker images | grep task-manager
```

### 1.2 Save Images to .tar Files

```bash
docker save task-manager-backend:latest -o backend.tar
docker save task-manager-frontend:latest -o frontend.tar

ls -lh *.tar
# Expected: two tar files
```

### 1.3 Transfer to All K3s Nodes

```bash
# Copy to master
scp backend.tar frontend.tar user@<MASTER_IP>:~/

# Copy to worker-1
scp backend.tar frontend.tar user@<WORKER1_IP>:~/

# Copy to worker-2
scp backend.tar frontend.tar user@<WORKER2_IP>:~/
```

### 1.4 Import Images on Each Node

Run this on **every node** (master, worker-1, worker-2):

```bash
# Import into K3s containerd
sudo k3s ctr images import ~/backend.tar
sudo k3s ctr images import ~/frontend.tar

# Verify
sudo k3s ctr images list | grep task-manager
# Expected:
# docker.io/library/task-manager-backend:latest
# docker.io/library/task-manager-frontend:latest
```

> **Why `imagePullPolicy: Never`?** — Since the images are pre-loaded locally and not on any registry, all Deployments set `imagePullPolicy: Never` to prevent K3s from trying to pull them from Docker Hub.

---

## Step 2 — Deploy to Kubernetes

### 2.1 Copy Manifests to the Master

```bash
# From your local machine or Phase 1 VM, copy the k8s folder to the master
scp -r k8s/ user@<MASTER_IP>:~/k8s/
```

### 2.2 Apply All Manifests (in order)

```bash
# SSH into the master
ssh user@<MASTER_IP>

# 1. Namespace first
kubectl apply -f ~/k8s/namespace.yaml

# 2. ConfigMaps and Secrets
kubectl apply -f ~/k8s/configmaps/app-config.yaml
kubectl apply -f ~/k8s/secrets/app-secrets.yaml

# 3. Database (PVC → init ConfigMap → Deployment → Service)
kubectl apply -f ~/k8s/database/pvc.yaml
kubectl apply -f ~/k8s/database/init-configmap.yaml
kubectl apply -f ~/k8s/database/deployment.yaml
kubectl apply -f ~/k8s/database/service.yaml

# 4. Wait for database to be ready
kubectl wait --for=condition=ready pod -l tier=database -n taskmanager --timeout=120s

# 5. Backend
kubectl apply -f ~/k8s/backend/deployment.yaml
kubectl apply -f ~/k8s/backend/service.yaml

# 6. Wait for backend to be ready
kubectl wait --for=condition=ready pod -l tier=backend -n taskmanager --timeout=120s

# 7. Frontend (nginx config → Deployment → Service)
kubectl apply -f ~/k8s/frontend/nginx-configmap.yaml
kubectl apply -f ~/k8s/frontend/deployment.yaml
kubectl apply -f ~/k8s/frontend/service.yaml
```

Or apply everything at once (if ordering isn't critical — K8s will retry):

```bash
kubectl apply -f ~/k8s/ --recursive
```

---

## Step 3 — Validation Tests

### Test 1 — All Pods Running

```bash
kubectl get pods -n taskmanager -o wide
# Expected: 5 pods (1 database + 2 backend + 2 frontend), all Running
```

### Test 2 — All Services

```bash
kubectl get svc -n taskmanager
# Expected:
# NAME               TYPE        CLUSTER-IP      PORT(S)
# database-service   ClusterIP   10.43.x.x       5432/TCP
# backend-service    ClusterIP   10.43.x.x       3000/TCP
# frontend-service   NodePort    10.43.x.x       80:30080/TCP
```

### Test 3 — PVC is Bound

```bash
kubectl get pvc -n taskmanager
# Expected:
# NAME           STATUS   VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS
# postgres-pvc   Bound    pvc-xx   1Gi        RWO            local-path
```

### Test 4 — API Health Check from Inside the Cluster

```bash
kubectl exec -n taskmanager deploy/backend -- curl -s http://localhost:3000/health
# Expected: {"status":"ok","timestamp":"..."}

# Also test via the service DNS
kubectl run curl-test --rm -it --restart=Never --image=alpine/curl -n taskmanager \
  -- curl -s http://backend-service:3000/health
# Expected: {"status":"ok","timestamp":"..."}
```

### Test 5 — API Endpoints from Inside the Cluster

```bash
# List tasks
kubectl run curl-test --rm -it --restart=Never --image=alpine/curl -n taskmanager \
  -- curl -s http://backend-service:3000/api/tasks

# Create a task
kubectl run curl-test2 --rm -it --restart=Never --image=alpine/curl -n taskmanager \
  -- curl -s -X POST http://backend-service:3000/api/tasks \
     -H "Content-Type: application/json" \
     -d '{"title":"K8s test task","description":"Created from inside the cluster"}'
```

### Test 6 — Frontend from Outside the VM

```bash
# From your host machine (or any machine that can reach the VMs):
curl -s -o /dev/null -w "%{http_code}" http://<ANY_NODE_IP>:30080/
# Expected: 200

# Or open in browser:
# http://<MASTER_IP>:30080
# http://<WORKER1_IP>:30080
# http://<WORKER2_IP>:30080
# All three work — NodePort is accessible on every node
```

### Test 7 — Pod Resilience (Self-Healing)

```bash
# Get backend pod names
kubectl get pods -n taskmanager -l tier=backend

# Delete one pod
kubectl delete pod -n taskmanager -l tier=backend --field-selector=metadata.name=$(kubectl get pods -n taskmanager -l tier=backend -o jsonpath='{.items[0].metadata.name}')

# Watch it restart
kubectl get pods -n taskmanager -l tier=backend -w
# Expected: replacement pod created immediately, reaches Running state
```

### Test 8 — Check Logs

```bash
# Database logs
kubectl logs -n taskmanager deploy/database --tail=20

# Backend logs
kubectl logs -n taskmanager deploy/backend --tail=20 --all-containers

# Frontend logs
kubectl logs -n taskmanager deploy/frontend --tail=20

# Follow logs in real time
kubectl logs -n taskmanager deploy/backend -f
```

### Test 9 — Resource Limits Verification

```bash
kubectl describe pod -n taskmanager -l tier=database | grep -A 4 "Limits\|Requests"
kubectl describe pod -n taskmanager -l tier=backend  | grep -A 4 "Limits\|Requests"
kubectl describe pod -n taskmanager -l tier=frontend | grep -A 4 "Limits\|Requests"

# Or use top (metrics-server must be installed — K3s includes it by default)
kubectl top pods -n taskmanager
```

---

## Useful Commands

```bash
# Overview of everything in the namespace
kubectl get all -n taskmanager

# Describe a failing pod
kubectl describe pod <POD_NAME> -n taskmanager

# Shell into a pod
kubectl exec -it -n taskmanager deploy/backend -- sh
kubectl exec -it -n taskmanager deploy/database -- psql -U taskuser -d taskmanager

# Restart a deployment (rolling restart)
kubectl rollout restart deployment/backend -n taskmanager

# Scale backend replicas
kubectl scale deployment/backend --replicas=3 -n taskmanager

# Delete everything and start over
kubectl delete namespace taskmanager
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Pod stuck in `ImagePullBackOff` | Image not imported on that node. Run `sudo k3s ctr images import ~/backend.tar` on the node where the pod is scheduled. Check with `kubectl describe pod <name> -n taskmanager`. |
| Pod stuck in `CrashLoopBackOff` | Check logs: `kubectl logs <pod> -n taskmanager`. Common cause: database not ready yet, or wrong env vars. |
| PVC stuck in `Pending` | Verify `local-path` StorageClass exists: `kubectl get sc`. K3s should have it by default. |
| Frontend returns 502 Bad Gateway | Backend pods aren't ready yet. Wait or check: `kubectl get pods -n taskmanager -l tier=backend` |
| Can't reach NodePort 30080 | Check firewall: `sudo ufw allow 30080/tcp` on all nodes. Also verify service: `kubectl get svc -n taskmanager` |
| `pg_isready` probe failing | Database still initialising. Check logs: `kubectl logs deploy/database -n taskmanager` |

## File Manifest

```
k8s/
├── namespace.yaml                  # taskmanager namespace
├── configmaps/
│   └── app-config.yaml             # DB_HOST, DB_PORT, DB_NAME, ports
├── secrets/
│   └── app-secrets.yaml            # DB_USER, DB_PASSWORD (base64)
├── database/
│   ├── pvc.yaml                    # 1Gi, local-path, RWO
│   ├── init-configmap.yaml         # SQL schema + seed data
│   ├── deployment.yaml             # postgres:16-alpine, 1 replica
│   └── service.yaml                # ClusterIP on 5432
├── backend/
│   ├── deployment.yaml             # task-manager-backend, 2 replicas
│   └── service.yaml                # ClusterIP on 3000
└── frontend/
    ├── nginx-configmap.yaml        # Overrides nginx.conf for K8s DNS
    ├── deployment.yaml             # task-manager-frontend, 2 replicas
    └── service.yaml                # NodePort 30080 → 80
```
