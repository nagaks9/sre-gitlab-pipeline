# SRE Monitoring Project

## Project Overview
This project demonstrates a basic monitoring setup using Prometheus and Grafana with Docker Compose.

## Technologies Used
- Docker
- Docker Compose
- Prometheus
- Grafana
- Node Exporter

## Project Features
- Configured Prometheus for metrics collection.
- Configured Node Exporter as a metrics target.
- Connected Grafana to Prometheus.
- Created a CPU monitoring dashboard.
- Practiced Grafana alert rule configuration.

## Run Locally

```bash
docker compose up -d
```

## Access Services
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000
- Prometheus Targets: http://localhost:9090/targets

## Stop Services

```bash
docker compose down
```

## Note
This is a local learning project. Node Exporter running in Docker Desktop may report Linux container environment metrics rather than full Windows host metrics.
