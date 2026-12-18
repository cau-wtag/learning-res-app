# Local Setup & Docker Compose

This guide covers environment configuration, running the four modular Docker Compose stacks, developing the frontend or backend locally, and managing PostgreSQL backups.

---

## Prerequisites

- **Docker** & **Docker Compose v2+**
- **Java 17** (for running the backend locally via `./mvnw`)
- **Node.js 20+** & **npm** (for running the frontend locally with Vite)

---

## 1. Environment Configuration

### Root `.env` (Docker Compose)

The database and backend Compose files read values from a root `.env` file. Create or update `.env` in the repository root:

```dotenv
DB_NAME=learning_res_db
DB_USER=learnadmin
DB_PASSWORD=<your-strong-password>
DB_PORT=5432
```

> **Security:** Never commit `.env` with real credentials to Git. When running `docker compose` from the repo root with `-f docker/...`, pass `--env-file .env` so Docker reliably loads the root variables.

### Frontend `.env`

Copy `frontend/.env.example` to `frontend/.env` when developing locally:

```bash
cp frontend/.env.example frontend/.env
```

Default value:

```dotenv
VITE_API_BASE=/api
```

---

## 2. Create the Shared Docker Network

All four Compose files attach to an external bridge network named `learning_app_net` so containers can resolve each other by container name (`learningres-db`, `learningres-backend`, `learningres-prometheus`, `learningres-mailpit`).

Create it once before starting any stack:

```bash
docker network create learning_app_net
```

---

## 3. Modular Docker Compose Stacks

The stack is split into four independent files under `docker/` so you can start, stop, or rebuild individual layers without touching the others.

| File | Services | Container(s) | Host Port(s) | Named Volumes |
| :--- | :--- | :--- | :--- | :--- |
| `docker/docker-compose.db.yml` | `postgres-db` (`postgres:16-alpine`) | `learningres-db` | `127.0.0.1:${DB_PORT}` -> `5432` | `postgres_data_volume` |
| `docker/docker-compose.backend.yml` | `backend` (Spring Boot) | `learningres-backend` | `8080` -> `8080` | — |
| `docker/docker-compose.frontend.yml` | `frontend` (React + Nginx) | `learningres-frontend` | `3000` -> `80` | — |
| `docker/docker-compose.monitoring.yml` | `prometheus`, `alertmanager`, `mailpit`, `grafana` | `learningres-prometheus`, `learningres-alertmanager`, `learningres-mailpit`, `learningres-grafana` | `9090`, `9093`, `8025`, `3100` -> `3000` | `prometheus_data_volume`, `grafana_data_volume` |

### Start Order

Start the database first, then the backend, frontend, and monitoring stacks:

```bash
docker compose --env-file .env -f docker/docker-compose.db.yml up -d
docker compose --env-file .env -f docker/docker-compose.backend.yml up -d --build
docker compose -f docker/docker-compose.frontend.yml up -d --build
docker compose -f docker/docker-compose.monitoring.yml up -d
```

> **Note (Database Initialization):** On first boot with an empty volume, `docker-compose.db.yml` automatically executes `backend/src/main/resources/db/schema.sql` via `/docker-entrypoint-initdb.d/01-schema.sql`. PostgreSQL is also bound to `127.0.0.1` so it is only reachable from your local machine and containers on `learning_app_net`.

### Verify Everything Is Running

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
curl -s http://localhost:8080/actuator/health
```

Expected health response contains `"status":"UP"`.

### Stop or Rebuild a Single Layer

```bash
# Stop only the backend
docker compose -f docker/docker-compose.backend.yml down

# Rebuild and restart after code changes
docker compose --env-file .env -f docker/docker-compose.backend.yml up -d --build
```

---

## 4. Running Services Locally (Without Rebuilding Images)

### Backend (`backend/`)

Keep `learningres-db` running in Docker, then run Spring Boot locally with the Maven wrapper:

```bash
cd backend
./mvnw spring-boot:run
```

### Frontend (`frontend/`)

The frontend uses **React 19** and **Vite 8** (`frontend/package.json`):

```bash
cd frontend
npm install
npm run dev      # Start Vite dev server
```

Other useful scripts:

```bash
npm run lint     # Run ESLint
npm run build    # Production build
npm run preview  # Preview production build locally
```

---

## 5. Database Backups & Restore

SQL backups are stored in `backups/` (for example, `backups/db_backup_20261029_112708.sql`).

### Create a Backup

Run the helper script from the repository root while `learningres-db` is running:

```bash
./backup_db.sh
```

*(If permission is denied, run `chmod +x backup_db.sh` once first.)*

### Restore from a Backup

```bash
docker exec -i learningres-db psql -U <DB_USER> -d <DB_NAME> < backups/<backup-file>.sql
```

> **Tip:** Replace `<DB_USER>` and `<DB_NAME>` with the values from your `.env` file. Always verify a backup restore uses a compatible PostgreSQL major version (`16` vs `15`).

---

## Related Guides

- [Back to README](../README.md)
- [Monitoring & Observability](monitoring.md)
- [Kubernetes, Helm & Secrets](kubernetes.md)