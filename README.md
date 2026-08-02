# workout-service — Centralized Logging & Metrics

Observability stack (Grafana + Loki + Promtail + Prometheus) for your **real**
`workout-service`. It replaces "SSH in with PuTTY and tail the log" with one Grafana
dashboard for logs **and** metrics.

`workout-service` runs on your Mac (host) on port **8082**. This stack runs in Docker and
reaches it two ways:
- **Prometheus** scrapes metrics at `host.docker.internal:8082/actuator/prometheus`
- **Promtail** tails the log file at `workout-service/logs/*.log` (mounted into the container)

---

## What was changed in workout-service (only two files, both backed up)

1. **`pom.xml`** — added `spring-boot-starter-actuator` and `micrometer-registry-prometheus`.
   This gives the app a `/actuator/prometheus` endpoint that exposes metrics.
2. **`application.properties`** — exposed the prometheus endpoint, enabled latency
   histograms, and turned on **file logging** to `logs/workout-service.log`.

Backups: `pom.xml.bak` and `application.properties.bak` sit next to the originals.
To undo everything, restore those two files and delete this folder.

---

## Run it — step by step

### 1. Start your infrastructure (Postgres/Kafka/Redis), if not already up
```bash
cd ~/projects/fitflow-infra
docker compose up -d
```

### 2. Rebuild & run workout-service (picks up the new dependencies)
```bash
cd ~/projects/workout-service
./mvnw spring-boot:run
```
Leave it running. It now writes logs to `workout-service/logs/workout-service.log`
and serves metrics at http://localhost:8082/actuator/prometheus.

**Verify metrics are live** (in a second terminal):
```bash
curl -s localhost:8082/actuator/prometheus | grep http_server_requests | head
```
You should see lines like `http_server_requests_seconds_count{...}`.

### 3. Start the observability stack
```bash
cd ~/projects/fitflow-observability
docker compose up -d
docker compose ps          # all five should be Up
```

### 4. Generate some traffic (so there's data to see)
Easiest: open Swagger UI at http://localhost:8082/swagger-ui.html and fire a few
requests. Or from the terminal:
```bash
# reads (always work, return 200 even with no data)
for i in $(seq 1 30); do curl -s "localhost:8082/api/v1/users/1/workouts" >/dev/null; done
# a write (adjust the JSON to match your LogWorkoutRequest fields)
curl -s -X POST localhost:8082/api/v1/workouts \
  -H 'Content-Type: application/json' \
  -d '{"userId":1,"activity":"run","durationMinutes":30}'
```

### 5. Open Grafana
http://localhost:3000 → menu → Dashboards → **"workout-service — Logs & Metrics"**.
Within ~30s you'll see logs streaming and the metric panels drawing.

Stop the stack: `docker compose down` (add `-v` to wipe stored data).

---

## What each panel proves

- **Live Logs (Loki):** the lines from `workout-service.log` — no SSH needed.
- **HTTP request rate by status:** from `http_server_requests_seconds_count`.
- **Request latency p95:** from the histogram buckets you enabled.
- **JVM memory / Process CPU:** JVM health, straight from Micrometer.

### Handy queries
```logql
{job="workout-service"}                          # all logs
{job="workout-service", level="ERROR"}           # only errors
{job="workout-service"} |= "db_timeout"          # text search
```
```promql
sum by (status) (rate(http_server_requests_seconds_count{job="workout-service"}[1m]))
histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket{job="workout-service"}[5m])))
jvm_memory_used_bytes{job="workout-service", area="heap"}
```

---

## The resume line this backs up

> Added centralized observability to a Spring Boot microservice (workout-service):
> instrumented it with Micrometer/Actuator for Prometheus metrics and structured file
> logging shipped via Promtail to Loki, and built Grafana dashboards for request rate,
> latency (p95), JVM health, and searchable logs — replacing manual log inspection over
> SSH (PuTTY).

---

## Troubleshooting

- **No metrics in Prometheus:** check http://localhost:9090/targets — the
  `workout-service` target should be UP. If it's down, make sure the app is running and
  `curl localhost:8082/actuator/prometheus` works.
- **No logs in Grafana:** confirm `workout-service/logs/workout-service.log` exists and is
  growing. Promtail only sees files under that folder.
- **`host.docker.internal` not resolving:** it's built into Docker Desktop on Mac; the
  compose file also adds `host-gateway` as a fallback.
