## Docker Compose Commands

### Start all services
```bash
docker compose up -d
```

### Check running containers
```bash
docker ps
```

### Check container logs
```bash
docker compose logs
```

### Check Prometheus targets
Open http://localhost:9090/targets

### Stop all services
```bash
docker compose down
```

### Restart services
```bash
docker compose restart
```

## Prometheus Queries

### Check target status
```promql
up
```

### CPU usage percentage
```promql
100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])))
```

## Docker Commands – Purpose and Usage

Run these commands in **Windows CMD or PowerShell**, inside the `sre-monitoring` project folder.

| Command | Purpose |
|---|---|
| `docker compose up -d` | Starts Prometheus, Grafana and Node Exporter containers in the background. |
| `docker ps` | Shows currently running Docker containers. |
| `docker compose ps` | Shows the status of services in this Compose project. |
| `docker compose logs` | Displays logs from all monitoring services. |
| `docker compose logs prometheus` | Displays only Prometheus logs. |
| `docker compose restart` | Restarts all monitoring services. |
| `docker compose down` | Stops and removes the containers and network created by Compose. |

## Monitoring URLs

| URL | Purpose |
|---|---|
| `http://localhost:9090` | Opens Prometheus web interface. |
| `http://localhost:9090/targets` | Checks whether monitoring targets are UP or DOWN. |
| `http://localhost:3000` | Opens Grafana dashboard. |
| `http://localhost:9100/metrics` | Displays Node Exporter metrics. |

## Prometheus Queries – Purpose

Run these queries in Prometheus → Graph.

### 1. Check target availability
```promql
up
```
Purpose: Checks whether configured monitoring targets are reachable. Value 1 means UP; 0 means DOWN.

### 2. CPU usage percentage
```promql
100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])))
```
Purpose: Calculates average CPU usage percentage across the reported CPUs.

### 3. CPU user time percentage
```promql
rate(node_cpu_seconds_total{mode="user"}[5m]) * 100
```
Purpose: Shows the percentage of CPU time spent running user processes (per CPU series).

## Important Note
Run Docker commands from the folder containing `docker-compose.yml`. Run PromQL queries in the Prometheus Graph page, not in Windows CMD.
