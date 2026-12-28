# SRE Monitoring – Troubleshooting Guide

## 1. Docker Container Not Running

**Problem:** Prometheus or Grafana container is not running.

**Check:**
```bash
docker ps -a
```

**Solution:**
```bash
docker compose up -d
```

## 2. Prometheus Target DOWN

**Problem:** A monitoring target shows DOWN.

**Check:** Open `http://localhost:9090/targets`

**Check logs:**
```bash
docker compose logs prometheus
```

**Solution:** Verify the target name and port in `prometheus.yml`.

## 3. Grafana Cannot Connect to Prometheus

**Problem:** Grafana datasource connection fails.

**Check:** Verify the Prometheus datasource URL.

**Correct Docker Compose URL:**
```text
http://prometheus:9090
```

## 4. Grafana Page Not Opening

**Problem:** Grafana is not accessible.

**Check:**
```bash
docker compose ps
docker compose logs grafana
```

**Solution:** Verify that port 3000 is available.

## 5. Restart Monitoring Services

```bash
docker compose restart
```

## 6. Stop Monitoring Services

```bash
docker compose down
```

## Important
Always check container status and logs before troubleshooting further.
