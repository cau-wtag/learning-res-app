# CI/CD Pipelines (GitHub Actions)

This repository uses two path-filtered GitHub Actions workflows under `.github/workflows/` to lint, build, publish multi-architecture Docker images (`linux/amd64`, `linux/arm64`), and automatically update image tags in `helmfile.yaml`.

---

## Pipeline Overview

```mermaid
flowchart LR
    PR[PR / Push to main] --> Path{Changed path}
    Path -->|backend/**| B1[SpotBugs + Checkstyle<br/>+ Maven Package]
    Path -->|frontend/**| F1[npm ci + ESLint<br/>+ Vite Build]

    B1 -->|main push only| B2[Multi-arch Docker Build<br/>& Push to Docker Hub]
    F1 -->|main push only| F2[Multi-arch Docker Build<br/>& Push to Docker Hub]

    B2 --> HF["Update tag in helmfile.yaml<br/>with yq + [skip ci]"]
    F2 --> HF
```

| Workflow | File | Triggers | Image Pushed |
| :--- | :--- | :--- | :--- |
| **Backend CI/CD** | `.github/workflows/backend-ci.yml` | `push` to `main` (`backend/**`, workflow file) & `pull_request` to `main` (`backend/**`) | `<DOCKERHUB_USERNAME>/learningres-backend:sha-<short>` |
| **Frontend CI/CD** | `.github/workflows/frontend-ci.yml` | `push` to `main` (`frontend/**`, workflow file) & `pull_request` to `main` (`frontend/**`) | `<DOCKERHUB_USERNAME>/learningres-frontend:sha-<short>` |

---

## Required Repository Secrets

Configure these under **GitHub → Settings → Secrets and variables → Actions**:

| Secret | Used By | Purpose |
| :--- | :--- | :--- |
| `DOCKERHUB_USERNAME` | Backend & Frontend | Docker Hub login and image namespace |
| `DOCKERHUB_TOKEN` | Backend & Frontend | Docker Hub access token for pushing images |

Both `docker-build-push` jobs also declare `permissions: contents: write` so `github-actions[bot]` can push updated image tags back to `main`.

---

## 1. Backend CI/CD (`backend-ci.yml`)

### Job 1: `build-and-test` (Lint & Compile Verification)
Runs on `ubuntu-latest` inside `./backend` on both pull requests and pushes to `main`:
1. Sets up **JDK 17 (`temurin`)** with Maven caching (`backend/pom.xml`).
2. Grants execute permission to `./mvnw`.
3. Runs static analysis and style checks:
   ```bash
   ./mvnw compile spotbugs:check checkstyle:check
   ```
4. Packages the application JAR:
   ```bash
   ./mvnw clean package -DskipTests
   ```
5. Uploads `backend/target/*.jar` as the **`backend-jar`** artifact (`if-no-files-found: error`).

### Job 2: `docker-build-push` (Build & Push Docker Image)
Runs **only on pushes to `main`** (`needs: build-and-test`):
1. Downloads the `backend-jar` artifact into `backend/target`.
2. Sets up **Docker Buildx** and logs in to Docker Hub.
3. Generates an immutable short SHA tag (`sha-<commit>`) via `docker/metadata-action@v5`.
4. Builds and pushes `linux/amd64,linux/arm64` images using `backend/Dockerfile`.
5. Updates the `backend` release tag in `helmfile.yaml` using `yq` and pushes with `[skip ci]`:
   ```bash
   yq -i '(.releases[] | select(.name == "backend") | .values[0].image.tag) = strenv(NEW_TAG)' helmfile.yaml
   git commit -m "chore(backend): update image tag to $NEW_TAG [skip ci]"
   ```

---

## 2. Frontend CI/CD (`frontend-ci.yml`)

### Job 1: `lint-and-build` (Lint & Build Verification)
Runs on `ubuntu-latest` inside `./frontend` on both pull requests and pushes to `main`:
1. Sets up **Node.js 20** with npm caching (`frontend/package-lock.json`).
2. Installs locked dependencies with `npm ci`.
3. Runs ESLint (`npm run lint`).
4. Builds the production Vite bundle (`npm run build`).

### Job 2: `docker-build-push` (Build & Push Docker Image)
Runs **only on pushes to `main`** (`needs: lint-and-build`):
1. Sets up **QEMU** and **Docker Buildx** (for cross-architecture builds).
2. Logs in to Docker Hub and generates a `sha-<commit>` tag.
3. Builds and pushes `linux/amd64,linux/arm64` images using `frontend/Dockerfile` with GitHub Actions layer caching (`cache-from: type=gha`, `cache-to: type=gha,mode=max`).
4. Updates the `frontend` release tag in `helmfile.yaml` using `yq` and commits with `[skip ci]`:
   ```bash
   yq -i '(.releases[] | select(.name == "frontend") | .values[0].image.tag) = strenv(NEW_TAG)' helmfile.yaml
   git commit -m "chore(frontend): update image tag to $NEW_TAG [skip ci]"
   ```

---

## Operational Notes

- **Preventing infinite loops:** Both auto-commit messages include `[skip ci]` so pushing the updated `helmfile.yaml` does not re-trigger workflows.
- **Rebase before push:** Each workflow runs `git pull --rebase origin main` before committing tag updates to avoid conflicts when backend and frontend pipelines finish close together.
- **Tests:** Backend packaging currently uses `-DskipTests`; remove the flag when unit/integration tests are ready to gate merges in CI.
- **Deploying the updated tags:** After CI commits a new tag to `helmfile.yaml`, pull `main` locally and run `helmfile -e dev sync` (see [Kubernetes, Helm & Secrets](kubernetes.md)).

---

## Related Guides

- [Back to README](../README.md)
- [Local Setup & Docker Compose](setup.md)
- [Monitoring & Observability](monitoring.md)
- [Kubernetes, Helm & Secrets](kubernetes.md)