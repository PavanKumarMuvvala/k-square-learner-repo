# Day 5 Notes – Kubernetes Autoscaling (HPA & VPA) and AWS RDS with Terraform

## 1. Overview
On Day 5, the focus was on two core production-readiness areas:
1. **Kubernetes Autoscaling:** Automatically adjusting workload capacity using **Horizontal Pod Autoscaler (HPA)** and **Vertical Pod Autoscaler (VPA)**.
2. **Infrastructure as Code (IaC):** Provisioning an **AWS RDS (PostgreSQL)** database and its networking/security configuration using **Terraform**.

---

## 2. Horizontal Pod Autoscaler (HPA)

### What It Does
HPA automatically scales the **number of Pod replicas** in a Deployment or ReplicaSet up or down based on observed metrics such as CPU or memory utilization.

### Prerequisites
* **Metrics Server** must be running in the cluster so Kubernetes can collect Pod CPU/memory usage.
* The target container should define **CPU/memory `requests`** in its Deployment spec (HPA calculates utilization percentages against `requests`).

### Key Commands
```bash
# Create an HPA targeting a Deployment (e.g., 50% CPU, min 1, max 5 replicas)
kubectl autoscale deployment claimdeploy --cpu-percent=50 --min=1 --max=5

# Check HPA status and current utilization
kubectl get hpa

# Watch autoscaling events in real time
kubectl get hpa -w
kubectl describe hpa claimdeploy
```

### Example HPA Manifest
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: claimdeploy-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: claimdeploy
  minReplicas: 2
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

---

## 3. Vertical Pod Autoscaler (VPA)

### What It Does
VPA automatically adjusts the **CPU and memory `requests` and `limits`** of containers inside Pods based on historical and real-time usage, rather than changing the number of replicas.

### Common Update Modes
* **`Off`:** Calculates and displays resource recommendations only; does not modify Pods.
* **`Initial`:** Applies recommended resources only when a new Pod is created.
* **`Auto`:** Automatically evicts and recreates Pods with updated resource requests/limits.

### Example VPA Manifest
```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: claimdeploy-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: claimdeploy
  updatePolicy:
    updateMode: "Auto"
```

### Key Commands
```bash
# Check VPA recommendations and status
kubectl get vpa
kubectl describe vpa claimdeploy-vpa
```

### HPA vs. VPA Quick Comparison
| Feature | HPA (Horizontal) | VPA (Vertical) |
| :--- | :--- | :--- |
| **What it scales** | Number of Pod replicas (scale out/in) | CPU & memory per Pod (scale up/down) |
| **Best for** | Stateless apps handling variable traffic | Stateful or single-instance workloads needing right-sizing |
| **Side effect** | Adds or removes Pods seamlessly | May recreate Pods to apply new resource sizes |
| **Using together** | Avoid targeting the same metric (e.g., CPU) with both HPA and VPA `Auto` simultaneously | Use VPA in `Off` mode for recommendations alongside HPA |

---

## 4. Creating AWS RDS with Terraform

### Objective
Replace the in-cluster test database with a managed **AWS RDS PostgreSQL** instance provisioned declaratively via Terraform, secured with a dedicated **Security Group** (`aws_security_group.rds`) and **DB Subnet Group**.

### Typical Terraform Workflow
```bash
# 1. Initialize providers and modules
terraform init

# 2. Validate syntax and configuration
terraform validate

# 3. Preview infrastructure changes
terraform plan

# 4. Provision AWS resources (RDS, Security Group, Subnet Group)
terraform apply

# 5. Inspect created outputs (e.g., RDS endpoint)
terraform output
```

### Core Components Created
* **`aws_security_group.rds`:** Controls inbound traffic on port **`5432`** (PostgreSQL) so only authorized sources (such as your Kubernetes nodes/EC2 security group) can connect.
* **`aws_db_subnet_group`:** Defines which VPC subnets RDS is allowed to launch in.
* **`aws_db_instance`:** Provisions the managed PostgreSQL database engine, instance class, storage, credentials, and backup/accessibility settings.

### Troubleshooting Note: Stuck `terraform apply` on EC2 Instance Connect
If the browser terminal freezes (e.g., `aws_security_group.rds: Still creating... [14m00s elapsed]`):
1. **Refreshing the browser tab does NOT delete or restart AWS resources**—it only resets the terminal view.
2. Open a **second EC2 Instance Connect tab** and check if Terraform is still running:
   ```bash
   ps aux | grep terraform
   ```
3. Verify directly in AWS whether the security group was already created:
   ```bash
   aws ec2 describe-security-groups --region eu-central-1 \
     --query "SecurityGroups[*].[GroupId,GroupName]" --output table
   ```
4. Avoid `kill -9` on Terraform to prevent stale state lock files; use `Ctrl+C` or `kill -TERM <pid>` instead, then run `terraform plan` to see what remains.

---

## 5. Summary
* **HPA** keeps stateless apps responsive by scaling the **number of Pods** based on live CPU/memory metrics.
* **VPA** right-sizes containers by adjusting **CPU and memory requests/limits** (or providing recommendations in `Off` mode).
* **Terraform + AWS RDS** provisions a managed PostgreSQL database, subnet group, and port `5432` security group repeatably and safely as code.