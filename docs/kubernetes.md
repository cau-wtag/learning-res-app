# Kubernetes, Helm & Secrets

This guide documents deploying `learning-res-app` to **Docker Desktop Kubernetes** using either the **raw manifests** (`k8s/`) or the **Helm + Helmfile** workflow (`charts/`, `helmfile.yaml`) with **SOPS**-encrypted secrets.

---

## Prerequisites

- **Docker Desktop** with **Kubernetes** enabled (`kubectl config current-context` -> `docker-desktop`)
- **`kubectl`**
- **Helm** (v3+) & **Helmfile** (for the Helm workflow)
- **SOPS** (and the `helm-secrets` plugin if decrypting `secrets.yaml` automatically during `helmfile` runs)

Verify your cluster context:

```bash
kubectl config current-context
kubectl get nodes
```

---

## Option A: Raw Kubernetes Manifests (`k8s/`)

Use the manifests in `k8s/` for a direct, single-environment deployment without Helm.

| File | Kind(s) | Purpose |
| :--- | :--- | :--- |
| `k8s/postgres-pvc.yaml` | `PersistentVolumeClaim` | `1Gi` `ReadWriteOnce` volume (`postgres-pvc`) |
| `k8s/postgres.yaml` | `Deployment`, `Service` | PostgreSQL container + `ClusterIP` service (`postgres:5432`) |
| `k8s/backend-config.yaml` | `ConfigMap` | Non-secret backend config (`SERVER_PORT`, `SPRING_PROFILES_ACTIVE=prod`, `SPRING_DATASOURCE_URL`) |
| `k8s/backend.yaml` | `Deployment`, `Service` | Spring Boot backend (`calebaugustine/learningres-backend`) + `learningres-backend:8080` service |
| `k8s/frontend.yaml` | `Deployment`, `Service` | React/Nginx frontend (`calebaugustine/learningres-frontend`, `64Mi/50m` req, `128Mi/200m` limit) + `frontend-service:80` |

### 1. Create the Database Secret

Both `k8s/postgres.yaml` and `k8s/backend.yaml` reference a Secret named `postgres-secret` with keys `DB_NAME`, `DB_USER`, and `DB_PASSWORD`:

```bash
kubectl create secret generic postgres-secret \
  --from-literal=DB_NAME=learning_res_db \
  --from-literal=DB_USER=learnadmin \
  --from-literal=DB_PASSWORD='<your-strong-password>'
```

### 2. Apply the Manifests

```bash
kubectl apply -f k8s/
```

Check rollout status:

```bash
kubectl get pods,svc,pvc
kubectl rollout status deployment/postgres
kubectl rollout status deployment/backend
kubectl rollout status deployment/frontend
```

> **Note (PostgreSQL Version Alignment):** Keep `k8s/postgres.yaml` aligned with `docker/docker-compose.db.yml` (`postgres:16-alpine`). If `postgres-pvc` was previously initialized with PostgreSQL 15, recreate the PVC or restore from a SQL backup in `backups/` before starting v16.

### 3. Access Services Locally (`ClusterIP`)

All services use `ClusterIP`, so use `port-forward` to access them from your browser:

```bash
# Frontend (http://localhost:3000)
kubectl port-forward svc/frontend-service 3000:80

# Backend (http://localhost:8080)
kubectl port-forward svc/learningres-backend 8080:8080
```

### 4. Tear Down

```bash
kubectl delete -f k8s/
```

---

## Option B: Helm & Helmfile (`helmfile.yaml`)

For repeatable, dependency-ordered deployments into the **`learning-res-dev`** namespace, use `helmfile.yaml` along with the local charts under `charts/`.

### Release Overview

| Release | Chart Source | Namespace | Dependencies (`needs`) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`postgres`** | `oci://registry-1.docker.io/bitnamicharts/postgresql` | `learning-res-dev` | — | `fullnameOverride: postgres`, DB `learning_res_db`, user `learnadmin`, `existingSecret: postgres-secret`, `1Gi` PVC |
| **`backend`** | `./charts/backend` | `learning-res-dev` | `learning-res-dev/postgres` | Loads encrypted `./secrets.yaml`, image tag `sha-98493cd` |
| **`frontend`** | `./charts/frontend` | `learning-res-dev` | `learning-res-dev/backend` | Image tag `sha-e78fe09` |

### Common Helmfile Commands

```bash
# Preview changes without applying
helmfile -e dev diff

# Deploy or upgrade all releases in dependency order
helmfile -e dev sync

# Check deployed releases
helm list -n learning-res-dev

# Remove all Helmfile-managed releases
helmfile -e dev destroy
```

### Verify Inside `learning-res-dev`

```bash
kubectl get pods,svc,pvc -n learning-res-dev
kubectl port-forward svc/frontend 3000:80 -n learning-res-dev
kubectl port-forward svc/backend 8080:8080 -n learning-res-dev
```

---

## Secret Management with SOPS

Sensitive values for Helmfile deployments are encrypted in **`secrets.yaml`** using rules defined in **`.sops.yaml`**.

```bash
# View decrypted contents in the terminal (without writing plaintext to disk)
sops -d secrets.yaml

# Edit encrypted secrets in place
sops secrets.yaml
```

> **Security:** Never commit decrypted secrets or plaintext `.env` files to Git. Only the SOPS-encrypted `secrets.yaml` and `.sops.yaml` belong in version control.

---

## Useful Debugging Commands

```bash
# Stream backend logs
kubectl logs -f deployment/backend -n learning-res-dev

# Inspect a failing pod (events, env vars, image pull errors)
kubectl describe pod -l app=backend -n learning-res-dev

# Open a psql shell inside the PostgreSQL pod
kubectl exec -it deploy/postgres -n learning-res-dev -- psql -U learnadmin -d learning_res_db
```

---

## Related Guides

- [Back to README](../README.md)
- [Local Setup & Docker Compose](setup.md)
- [Monitoring & Observability](monitoring.md)