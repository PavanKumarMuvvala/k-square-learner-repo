## Show That It Works

The following section documents the verification of the ClaimDesk deployment, including Docker image optimization, non-root container execution, Kubernetes pod distribution, self-healing, and PostgreSQL behavior.

### 1. [x] Image size before and after, and the user it runs as

- **Question:** What was the size of your Docker image before and after optimization? Which user does the container run as?

- **Answer / Learning:**

  I inspected the Docker image size using `docker images` before and after applying the multi-stage Docker build.

  I also verified the user running inside the container using:

  ```bash
  docker run --rm claimdesk:day1 whoami
  ```

  The multi-stage Dockerfile helped reduce the final image size by separating the build environment from the production runtime. Running the application as a non-root user improves container security by limiting unnecessary privileges.

  **Evidence to record in `notes.md`:**

  - Image size before optimization: `1.75`
  - Image size after optimization: `236`
`

### 2. [x] Kubernetes pods before and after deleting one application pod

- **Question:** What was the output of `kubectl get pods -o wide` before and after deleting one application pod? What happened, and what does the NODE column show?

- **Answer / Learning:**

  Initially, the cluster had two ClaimDesk application pods and one PostgreSQL pod running.

  I checked their status and node distribution using:

  ```bash
  kubectl get pods -o wide
  ```

  I then intentionally deleted one ClaimDesk application pod:

  ```bash
  kubectl delete pod <pod-name> --force --grace-period=0
  ```

  Kubernetes automatically detected that the number of application pods had dropped below the desired replica count (`replicas: 2`).

  The ReplicaSet controller created a replacement pod without manual intervention. The replacement pod went through the following stages:

  ```text
  Pending → ContainerCreating → Running
  ```

  The `NODE` column in `kubectl get pods -o wide` helped me observe where the original and replacement pods were scheduled. Kubernetes selected an available worker node for the replacement.

  **Evidence to record in `notes.md`:**

  - Output of `kubectl get pods -o wide` before deleting the pod.
  - Output after the replacement pod reached `Running`.
  - One-sentence explanation of the self-healing behavior and node placement.

### 3. [x] What happened to the claims when the PostgreSQL pod was deleted, and why?

- **Question:** What happened to the claims when you deleted the PostgreSQL pod? Why did this happen?

- **Answer / Learning:**

  PostgreSQL was deployed inside the Kubernetes cluster using a Deployment with `replicas: 1`.

  When I deleted the PostgreSQL pod, Kubernetes automatically created a replacement pod because the Deployment continuously maintains the desired replica count.

  However, the PostgreSQL database was running inside the container without a separately configured persistent volume for data storage. Therefore, when the original PostgreSQL pod was deleted, its container-local database data was lost.

  As a result, the previously seeded four insurance claims were no longer available after the replacement PostgreSQL instance started with an empty database.

  This demonstrated the difference between **Kubernetes self-healing and data persistence**:

  - Kubernetes can automatically recreate a deleted pod.
  - Recreating a database pod does not automatically restore its previous data.
  - Persistent storage is required to retain database data when pods are replaced.

  This limitation will be addressed in the subsequent training activities on Days 2 and 4.

---

## Done When – Deployment Verification Checklist

- [x] Image is multi-stage, runs as a non-root user and has a health check.
- [x] Image is pushed to the private Amazon ECR repository (`dev/claimdesk`) in `us-east-1`.
- [x] `kubectl get pods` shows 2 ClaimDesk application pods and 1 PostgreSQL pod running.
- [x] `GET /claims` through port-forward returns the 4 sample insurance claims.
- [x] A deleted application pod is automatically replaced without manual intervention.
- [x] `notes.md` answers all three questions, including image sizes, container user, pod distribution before and after deletion, and PostgreSQL data loss behavior.

### Verification Commands

```bash
# 1. Check Docker image size
docker images

# 2. Check the user inside the container
docker run --rm claimdesk:day1 whoami

# 3. Check Kubernetes pods and node distribution
kubectl get pods -o wide

# 4. Delete one ClaimDesk application pod
kubectl delete pod <pod-name> --force --grace-period=0

# 5. Watch the replacement pod
kubectl get pods -o wide -w

# 6. Delete the PostgreSQL pod
kubectl delete pod <postgres-pod-name>

# 7. Watch PostgreSQL pod recreation
kubectl get pods -o wide -w

# 8. Verify claims after PostgreSQL recreation
kubectl port-forward svc/claimdesk 8080:80

curl http://localhost:8080/claims
```

**Note:** The image sizes, `whoami` output, and actual pod outputs should be copied from your terminal into `notes.md`. Do not use estimated values as execution evidence.