# SRE Monitoring Architecture

## Project Workflow

1. **Node Exporter:** Collects system-level metrics.
2. **Prometheus:** Scrapes and stores metrics from Node Exporter.
3. **Grafana:** Connects to Prometheus and displays metrics through dashboards.
4. **Grafana Alerting:** Evaluates alert rules to identify potential issues.

## Architecture Diagram

```text
        Docker Environment
               |
        Node Exporter
          Port 9100
               |
               v
          Prometheus
          Port 9090
               |
               v
           Grafana
          Port 3000
               |
         Dashboards
          & Alerts
```

## Purpose

This architecture demonstrates how monitoring tools work together to collect, store, visualize, and alert on system metrics.

## Technologies
- Docker Compose
- Node Exporter
- Prometheus
- Grafana

## Note
This is a local monitoring lab running through Docker Compose.
