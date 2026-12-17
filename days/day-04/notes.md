# Day 4 Assignment – Kubernetes Application Lifecycle Management

## Objective
Deploy and manage the **ClaimDesk** FastAPI + PostgreSQL application on a self-managed Kubernetes cluster (`kubeadm` with `kmaster` and `kworker`) to demonstrate:
- Application versioning (`v1` and `v2`) on Docker Hub
- Deployment of `v1` on Kubernetes
- Rolling updates from `v1` to `v2`
- API response differences between `v1` and `v2`
- Rollback from `v2` to `v1`
- Manual scaling (`2 → 5 → 1` and back to `3` replicas)
- Self-healing (Pod deletion and container restart via `/admin/crash`)

---

## Architecture Overview
- **Control Plane (`kmaster`):** Manages cluster state (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`) and runs `kubectl` commands.
- **Worker Node (`kworker`):** Runs the `claimdeploy` application Pods and `postgres` Pod via `kubelet`, `containerd`, and `kube-proxy`.
- **Service (`claim-service`):** `NodePort` service exposing internal `ClusterIP` (`10.107.65.214:80`) on node port **`30080`**, forwarding traffic to container port **`8000`**.
- **Database (`postgres`):** In-cluster PostgreSQL instance exposed internally via `postgres:5432`.

---

## 1. Docker Hub Repository (`v1` and `v2`)

Both versions were built from the ClaimDesk project, tested locally with PostgreSQL on a shared Docker network (`claimdesk-net`), and pushed to Docker Hub (`hemanthmuvvala/claimdesk`).

### Commands Executed
```bash
# Task 1: Build, test, and push v1 (original description format)
docker build -t hemanthmuvvala/claimdesk:v1 .

docker network create claimdesk-net
docker run -d --name claims-db --network claimdesk-net \
  -e POSTGRES_USER=claims \
  -e POSTGRES_PASSWORD=claims \
  -e POSTGRES_DB=claims \
  postgres:16-alpine

docker run -d --name claimdesk-v1 --network claimdesk-net -p 8000:8000 \
  -e DATABASE_URL="postgresql://claims:claims@claims-db:5432/claims" \
  hemanthmuvvala/claimdesk:v1

docker login
docker push hemanthmuvvala/claimdesk:v1

# Task 2: Update GET /claims in app/main.py to return lowercase description
docker stop claimdesk-v1 && docker rm claimdesk-v1
docker build -t hemanthmuvvala/claimdesk:v2 .

docker run -d --name claimdesk-v2 --network claimdesk-net -p 8000:8000 \
  -e DATABASE_URL="postgresql://claims:claims@claims-db:5432/claims" \
  hemanthmuvvala/claimdesk:v2

docker push hemanthmuvvala/claimdesk:v2
```

### Key Change in `v2` (`app/main.py`)
```python
@app.get("/claims", response_model=list[Claim])
def list_claims(limit: int = 50):
    with get_conn() as conn:
        rows = conn.execute(
            "SELECT * FROM claims ORDER BY id DESC LIMIT %s", (limit,)
        ).fetchall()
    for row in rows:
        row["description"] = (row["description"] or "").lower()
    return rows
```

### Evidence (Screenshots)
- Local ClaimDesk + PostgreSQL test on `claimdesk-net` before pushing:
  ![Local Docker test](day-04-01.png)
- Local Docker images showing `hemanthmuvvala/claimdesk:v1` and `hemanthmuvvala/claimdesk:v2`:
  ![Docker Images v1 and v2](day-04-03.png)
- Push of `hemanthmuvvala/claimdesk:v2` to Docker Hub (`digest: sha256:49685b9bc79c7ba17aa28b39a3d25b5fa9b1791d128ae79ef35f36ce7bb9ef36`):
  ![Docker Push v2](day-04-02.png)

---

## 2. Successful Deployment of Version `v1` on Kubernetes

### Commands Executed (on `kmaster`)
```bash
# Verify cluster pods and services
kubectl get pods,svc

# Verify/set image to v1 and check rollout
kubectl get deploy claimdeploy -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
kubectl rollout status deployment/claimdeploy
kubectl get pods -l app=claimdeploy -o wide

# Create a claim (POST) and retrieve claims (GET)
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')

curl -i -X POST "http://${NODE_IP}:30080/claims" \
  -H "Content-Type: application/json" \
  -d '{
    "policy_number": "MM-POL-10234",
    "customer_name": "Priya Nair",
    "claim_type": "motor",
    "amount": "45000.00",
    "description": "Front Bumper Dented On Highway"
  }'

curl -s "http://${NODE_IP}:30080/claims"
```

### Sample Output (`v1`)
```text
HTTP/1.1 201 Created
date: Thu, 17 Dec 2026 11:44:54 GMT
server: uvicorn
content-length: 177
content-type: application/json

{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":"45000.00","description":"Front Bumper Dented On Highway","id":2,"status":"submitted"}
```

### Evidence (Screenshot)
![Deployment v1 and POST/GET Verification](day-04-04.png)

---

## 3. Rolling Update from `v1` to `v2` & API Response Comparison

### Commands Executed (on `kmaster`)
```bash
# Container name in claimdeploy is 'claim'
kubectl set image deployment/claimdeploy claim=hemanthmuvvala/claimdesk:v2
kubectl rollout status deployment/claimdeploy
kubectl get pods -l app=claimdeploy -o wide

# Verify v2 returns lowercase descriptions while keeping existing records
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
curl -s "http://${NODE_IP}:30080/claims"
```

### API Response Comparison (`v1` vs `v2`)

| Version | Image Tag | `GET /claims` `description` Output |
| :--- | :--- | :--- |
| **v1** | `hemanthmuvvala/claimdesk:v1` | `"Front Bumper Dented On Highway"` (original casing) |
| **v2** | `hemanthmuvvala/claimdesk:v2` | `"front bumper dented on highway"` (lowercase) |

### Evidence (Screenshot)
![Rolling Update to v2 and Lowercase API Output](day-04-05.png)

---

## 4. Rollback from `v2` to `v1`

### Commands Executed (on `kmaster`)
```bash
kubectl rollout undo deployment/claimdeploy
kubectl rollout status deployment/claimdeploy
kubectl get deploy claimdeploy -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'

NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
curl -s "http://${NODE_IP}:30080/claims"
```

### Result
- Deployment rolled back cleanly to `hemanthmuvvala/claimdesk:v1`.
- `GET /claims` once again returned `"description": "Front Bumper Dented On Highway"` in its original casing.

### Evidence (Screenshots)
![Rollback to v1 Output](day-04-06.png)
![Rollback Status Confirmation](day-04-07.png)

---

## 5. Manual Scaling (`5` Replicas → `1` Replica → `3` Replicas)

### Commands Executed (on `kmaster`)
```bash
# Scale up to 5 replicas
kubectl scale deployment/claimdeploy --replicas=5
kubectl rollout status deployment/claimdeploy

# Scale down to 1 replica and observe termination
kubectl scale deployment/claimdeploy --replicas=1
kubectl get pods -l app=claimdeploy -w

# Verify application remains accessible at 1 replica
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
curl -s "http://${NODE_IP}:30080/claims"

# Scale back to 3 replicas for self-healing test
kubectl scale deployment/claimdeploy --replicas=3
kubectl rollout status deployment/claimdeploy
kubectl get pods -l app=claimdeploy -o wide
```

### Evidence (Screenshots)
- Scaling up to **5** replicas:
  ![Scale Up to 5 Replicas](day-04-08.png)
- Scaling down to **1** replica (pods terminating cleanly) and verifying `GET /claims`:
  ![Scale Down to 1 Replica](day-04-09.png)

---

## 6. Kubernetes Self-Healing (Pod Deletion & Container Failure)

### A. Replacement Pod Creation (Pod Deletion)
```bash
kubectl delete pod claimdeploy-799b494cf6-7w4cw
kubectl get pods -l app=claimdeploy
```
Output showed `claimdeploy-799b494cf6-7w4cw` deleted and automatically replaced by a new Pod `claimdeploy-799b494cf6-gt8ld` (`AGE: 5s`, `RESTARTS: 0`), maintaining the desired replica count of **3**:
```text
NAME                           READY   STATUS    RESTARTS   AGE
claimdeploy-799b494cf6-gt8ld   1/1     Running   0          5s
claimdeploy-799b494cf6-mnxm7   1/1     Running   0          2m43s
claimdeploy-799b494cf6-tqwbm   1/1     Running   0          2m43s
```

### B. Container Restart (`/admin/crash`)
```bash
# Enable demo crash endpoint
kubectl set env deployment/claimdeploy ENABLE_CRASH_ENDPOINT=true
kubectl rollout status deployment/claimdeploy

# Trigger crash against Service or port-forwarded Pod
kubectl port-forward pod/claimdeploy-799b494cf6-mnxm7 8080:8000 &
PF_PID=$!
sleep 2
curl -i -X POST http://localhost:8080/admin/crash || true
kill $PF_PID 2>/dev/null || true
sleep 3
kubectl get pods -l app=claimdeploy
```
`curl: (52) Empty reply from server` confirmed the process exited abruptly, after which `kubelet` automatically restarted the crashed container inside the **same Pod**.

### Key Difference: Container Restart vs. Replacement Pod
- **Container Restart (`/admin/crash`):** The Pod object (name and IP) remains the same; only the crashed container inside it restarts, and the Pod's `RESTARTS` counter increments.
- **Replacement Pod (`kubectl delete pod`):** The entire Pod object is removed, and the Deployment's ReplicaSet creates a brand-new Pod with a new name, new Pod IP, and `RESTARTS: 0`.
