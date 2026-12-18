# Learning Resource Application

Full-stack learning resource platform built with **Spring Boot (Java 17)**, **React 19 + Vite 8**, and **PostgreSQL**, containerized with modular **Docker Compose** files, deployed to **Kubernetes** (raw manifests and **Helmfile + SOPS**), and monitored end-to-end with **Prometheus**, **Alertmanager**, **Mailpit**, and **Grafana**.

---

## Architecture Overview

```mermaid
flowchart LR
    User([Browser / User]) --> FE[Frontend<br/>React + Nginx :3000]
    FE --> BE[Backend<br/>Spring Boot :8080]
    BE --> DB[(PostgreSQL :5432)]

    Prom[Prometheus :9090] -->|scrapes /actuator/prometheus| BE
    Prom -->|fires alerts| AM[Alertmanager :9093]
    AM -->|SMTP :1025| MP[Mailpit :8025]
    Graf[Grafana :3100] -->|PromQL queries| Prom
```

*All Docker Compose services communicate over the external bridge network `learning_app_net`.*

---

## Tech Stack

| Layer | Technology | Container / Target | Default Port |
| :--- | :--- | :--- | :--- |
| **Frontend** | React 19, Vite 8, Nginx | `learningres-frontend` | `3000` (`-> 80`) |
| **Backend** | Spring Boot (Java 17, Maven) | `learningres-backend` | `8080` |
| **Database** | PostgreSQL (`16-alpine` Docker / `k8s` aligned) | `learningres-db` | `127.0.0.1:${DB_PORT}` (`-> 5432`) |
| **Metrics** | Prometheus `v3.2.1` | `learningres-prometheus` | `9090` |
| **Alerting** | Alertmanager `v0.28.1` + Go templates | `learningres-alertmanager` | `9093` |
| **Local SMTP** | Mailpit `v1.22` | `learningres-mailpit` | `8025` (Web UI) |
| **Dashboards** | Grafana `13.3` | `learningres-grafana` | `3100` (`-> 3000`) |
| **Orchestration** | Docker Compose, Kubernetes (Docker Desktop), Helm & Helmfile | `learning-res-dev` namespace | — |
| **Secrets** | SOPS + Age/GPG (`.sops.yaml`, `secrets.yaml`) | — | — |

---

## Project Structure

```text
learning-res-app/
├── backend/                  # Spring Boot API (Java 17, Maven, Dockerfile)
├── frontend/                 # React 19 + Vite 8 + Nginx client
├── docker/                   # Modular Compose files (db, backend, frontend, monitoring)
├── monitoring/               # Prometheus, Alertmanager, email.tmpl, Grafana dashboards
├── k8s/                      # Raw Kubernetes manifests (Deployment, Service, ConfigMap, PVC)
├── charts/                   # Local Helm charts (backend, frontend)
├── backups/                  # PostgreSQL SQL dumps
├── docs/                     # Detailed guides (setup, monitoring, kubernetes)
├── backup_db.sh              # PostgreSQL backup helper script
├── helmfile.yaml             # Helmfile release orchestration (postgres, backend, frontend)
├── .sops.yaml                # SOPS encryption rules
├── .github/workflows/        # Backend & frontend CI/CD pipelines
└── secrets.yaml              # SOPS-encrypted secrets for Helmfile
```

---

## Quick Start (Docker Compose)

> Requires **Docker** and **Docker Compose v2+** and a populated `.env` file in the repo root.

```bash
# 1. Create the shared Docker network (one-time)
docker network create learning_app_net

# 2. Start all stacks in order
docker compose -f docker/docker-compose.db.yml up -d
docker compose -f docker/docker-compose.backend.yml up -d
docker compose -f docker/docker-compose.frontend.yml up -d
docker compose -f docker/docker-compose.monitoring.yml up -d
```

**Verify:**

```bash
curl -s http://localhost:8080/actuator/health
```

Expected response contains `"status":"UP"`.

### Service URLs

- **Frontend:** `http://localhost:3000`
- **Backend API / Actuator:** `http://localhost:8080` · `/actuator/prometheus`
- **Prometheus:** `http://localhost:9090`
- **Alertmanager:** `http://localhost:9093`
- **Grafana:** `http://localhost:3100`
- **Mailpit UI:** `http://localhost:8025`

---

## Documentation

| Guide | What it covers |
| :--- | :--- |
| [**Local Setup & Docker Compose**](docs/setup.md) | Environment variables, modular Compose stack, frontend dev server, and DB backups (`backup_db.sh`) |
| [**Monitoring & Observability**](docs/monitoring.md) | Prometheus scrape config, alert rules, Alertmanager + Mailpit templates, and Grafana dashboards |
| [**Kubernetes, Helm & Secrets**](docs/kubernetes.md) | Raw `k8s/` manifests, Helm charts, Helmfile (`learning-res-dev`), and SOPS secret management |
| [**CI/CD Pipelines**](docs/ci-cd.md) | GitHub Actions workflows for backend/frontend linting, multi-arch Docker builds, and `helmfile.yaml` tag updates |

---

## Roadmap

- [x] Containerize PostgreSQL, Spring Boot backend, and React/Nginx frontend
- [x] Expose `/actuator/prometheus` and integrate Prometheus, Alertmanager, and Mailpit
- [x] Configure Grafana with JVM Micrometer (`4701`) and custom `learningres-overview.json`
- [x] Add raw Kubernetes manifests, Helm charts, Helmfile, and SOPS secrets
- [ ] Deploy Loki + Grafana Alloy for centralized log aggregation
- [ ] Auto-provision Grafana dashboards and Prometheus data source via Docker Compose