# Monitoring & Observability

This guide documents the metrics, alerting, email notification, and visualization stack for `learningres-backend` running via `docker/docker-compose.monitoring.yml` on the `learning_app_net` Docker network.

---

## Stack Overview

| Component | Image | Container | Host Port | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Prometheus** | `prom/prometheus:v3.2.1` | `learningres-prometheus` | `9090` | Scrapes `/actuator/prometheus` and evaluates alert rules |
| **Alertmanager** | `prom/alertmanager:v0.28.1` | `learningres-alertmanager` | `9093` | Groups, deduplicates, and routes firing alerts |
| **Mailpit** | `axllent/mailpit:v1.22` | `learningres-mailpit` | `8025` (UI) | Captures local SMTP alert emails (`:1025` internal) |
| **Grafana** | `grafana/grafana:13.3` | `learningres-grafana` | `3100` (`-> 3000`) | Dashboards and PromQL exploration |

### Configuration Files

```text
monitoring/
├── prometheus.yml                         # Scrape jobs, intervals, and Alertmanager target
├── alert-rules.yml                        # Prometheus alerting rules
├── alertmanager.yml                       # SMTP routing and grouping rules
├── email.tmpl                             # Custom Go templates (subject, HTML, text)
└── dashboards/
    └── learningres-overview.json          # Custom Grafana JSON dashboard
```

---

## 1. Prometheus Metrics & Scraping

Spring Boot Actuator exposes Micrometer Prometheus metrics at `http://learningres-backend:8080/actuator/prometheus`.

Key settings in `monitoring/prometheus.yml`:

- **`scrape_interval` / `evaluation_interval`:** `15s`
- **Job name:** `spring-boot-backend`
- **Target:** `learningres-backend:8080`
- **Static label:** `application: 'learningres-backend'`
- **Alertmanager target:** `learningres-alertmanager:9093`

### Verify Metrics Ingestion

Check that Prometheus sees the backend as `UP` (`"1"`):

```bash
curl -sG "http://localhost:9090/api/v1/query" \
  --data-urlencode 'query=up{application="learningres-backend"}'
```

Check that HTTP request metrics carry the `application="learningres-backend"` label:

```bash
curl -sG "http://localhost:9090/api/v1/query" \
  --data-urlencode 'query=http_server_requests_seconds_count{application="learningres-backend"}'
```

> **Note:** Always use `curl -sG --data-urlencode` when querying PromQL from the terminal—unencoded `{}` braces are stripped by `curl` globbing.

---

## 2. Alert Rules (`monitoring/alert-rules.yml`)

Two critical alerts are defined under the `backend-alerts` group:

| Alert | Severity | Condition | `for` | Summary |
| :--- | :--- | :--- | :--- | :--- |
| **`BackendDown`** | `critical` | `up{job="spring-boot-backend"} == 0` | `30s` | Spring Boot backend is unreachable |
| **`BackendHighErrorRate`** | `critical` | `5xx` error rate `> 5%` over `5m` (`application="learningres-backend"`) | `1m` | High 5xx error rate on Spring Boot backend |

### Validate Alert Rules

```bash
docker exec learningres-prometheus promtool check rules /etc/prometheus/alert-rules.yml
docker restart learningres-prometheus
```

Inspect active rule health and state at `http://localhost:9090/alerts`.

> **Gotcha (Label Matching):** Ensure `BackendHighErrorRate` uses `application="learningres-backend"` to match the static label set in `monitoring/prometheus.yml`. A mismatched label (such as `application="backend"`) silently returns no data and prevents the alert from firing.

---

## 3. Alertmanager & Mailpit Email Templates

Alertmanager (`monitoring/alertmanager.yml`) routes alerts from Prometheus to the local Mailpit container:

- **SMTP Smarthost:** `learningres-mailpit:1025` (`smtp_require_tls: false`)
- **Sender:** `alerts@learningres.local`
- **Grouping:** `['alertname', 'service']` (`group_wait: 10s`, `group_interval: 1m`, `repeat_interval: 1h`)
- **Resolution emails:** `send_resolved: true`
- **Template file:** `/etc/alertmanager/email.tmpl` (formats alert subject, HTML body, and plain-text fallback)

View captured alert and recovery emails in Mailpit at `http://localhost:8025`.

### Test Outage Alerting End-to-End

```bash
# Trigger BackendDown
docker stop learningres-backend

# After ~45–60s, check http://localhost:9090/alerts and http://localhost:8025

# Restore and verify recovery email
docker start learningres-backend
```

---

## 4. Grafana Dashboards

Grafana connects to Prometheus (`http://learningres-prometheus:9090`) using the data source UID **`fg7jelihmi7eof`**.

| Dashboard | Source | Purpose |
| :--- | :--- | :--- |
| **JVM Micrometer (`4701`)** | Grafana Labs (patched to UID `fg7jelihmi7eof`) | Detailed JVM memory, GC, threads, and class loading |
| **LearningRes Backend - Overview** | `monitoring/dashboards/learningres-overview.json` | Focused at-a-glance health, uptime, CPU, heap, and request/thread activity |

### Custom Overview Panels (`learningres-overview.json`)

- **Backend Status (`stat`):** `up{application="learningres-backend"}` — green `UP` / red `DOWN`
- **Uptime (`stat`):** `process_uptime_seconds{application="learningres-backend"} * up{application="learningres-backend"}` — drops to `0s` cleanly during downtime
- **Process CPU Usage (`gauge`):** `process_cpu_usage{application="learningres-backend"}` (`percentunit`)
- **JVM Heap Memory Used (`timeseries`):** `sum(jvm_memory_used_bytes{application="learningres-backend", area="heap"})`
- **Additional UI-added panel:** HTTP Request Rate (`rate(http_server_requests_seconds_count{...}[1m])`) or Live JVM Threads

### Important Gotchas

> **Outage Detection:** Do **not** rely on `process_uptime_seconds` alone to detect downtime. When the container stops, scraping stops and Grafana retains the last reported value. Always use `up` (or multiply uptime by `up`).

> **Exporting Dashboard JSON:** When saving UI edits back to `monitoring/dashboards/learningres-overview.json` via **Export → Export as JSON**, leave **Export for sharing externally** turned **OFF**. Turning it on replaces `fg7jelihmi7eof` with `${DS_PROMETHEUS}`, breaking panel queries on re-import.

---

## Planned Improvements

- [ ] Deploy **Loki** + **Grafana Alloy** for centralized `learningres-backend` log aggregation in Grafana
- [ ] Add Grafana provisioning YAML files to auto-load the Prometheus data source and `learningres-overview.json` on container startup

---

## Related Guides

- [Back to README](../README.md)
- [Local Setup & Docker Compose](setup.md)
- [Kubernetes, Helm & Secrets](kubernetes.md)