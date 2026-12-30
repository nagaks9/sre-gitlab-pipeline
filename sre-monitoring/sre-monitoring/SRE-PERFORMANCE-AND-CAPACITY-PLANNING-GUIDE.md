# SRE Performance Monitoring and Capacity Planning Guide

## 1. Introduction

Performance Monitoring and Capacity Planning help SRE teams maintain application performance, availability, and infrastructure stability.

Objectives:
- Identify performance bottlenecks.
- Monitor resource utilization.
- Prevent resource exhaustion.
- Forecast infrastructure requirements.
- Maintain application responsiveness.
- Scale infrastructure based on demand.

## 2. Important Performance Metrics

### CPU Utilization

Measures how much processing capacity is being used.

Linux command:

```bash
top
```

Docker command:

```bash
docker stats
```

Kubernetes command:

```bash
kubectl top nodes
kubectl top pods -A
```

### Memory Utilization

Measures how much memory is being consumed.

Linux:

```bash
free -h
```

Docker:

```bash
docker stats
```

Kubernetes:

```bash
kubectl top pods -A
```

### Disk Utilization

Measures available and used storage.

```bash
df -h
du -sh /var/log
```

### Network Utilization

Network monitoring helps identify:
- High traffic.
- Packet loss.
- Network latency.
- Connection failures.
- Bandwidth saturation.

Useful Linux commands:

```bash
ip addr
ss -tulnp
ping example.com
```

## 3. Application Performance Metrics

Important application metrics include:

| Metric | Description |
|---|---|
| Latency | Time taken to process a request |
| Throughput | Requests processed per unit of time |
| Error rate | Percentage of failed requests |
| Availability | Percentage of successful service availability |
| Saturation | How close a resource is to its capacity |

## 4. Prometheus Performance Monitoring

Prometheus collects time-series metrics from configured targets.

### CPU Utilization

```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

### Memory Utilization

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes /
  node_memory_MemTotal_bytes
)
```

### Disk Utilization

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}
  /
  node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}
)
```

Note: These queries depend on Node Exporter metrics and the availability of the relevant filesystem metrics.

## 5. What is Capacity Planning?

Capacity Planning is the process of estimating the resources required to support current and future workloads.

Resources include:
- CPU.
- Memory.
- Storage.
- Network bandwidth.
- Application replicas.
- Database capacity.

### Example

Current workload:
- 2 application replicas.
- 1 CPU core requested per replica.
- 1 GB memory requested per replica.

If traffic doubles, the SRE team evaluates whether to increase replicas or resources based on actual utilization, limits, and performance requirements.

## 6. Vertical Scaling

Vertical scaling means increasing the resources assigned to an existing server or workload.

Example:
- Increase CPU allocation.
- Increase memory allocation.
- Upgrade instance size.

Advantages:
- Simple to understand.
- May require fewer application changes.

Limitations:
- Hardware or instance size limits.
- Potential disruption during resizing.
- May not provide horizontal fault tolerance.

## 7. Horizontal Scaling

Horizontal scaling means adding more servers or application instances.

Example:

```text
Before:
Application Replica 1

After:
Application Replica 1
Application Replica 2
Application Replica 3
```

Advantages:
- Supports higher traffic.
- Improves workload distribution.
- Can improve availability when designed correctly.

Limitations:
- Requires suitable application architecture.
- Requires load balancing.
- Stateful workloads need additional planning.

## 8. Kubernetes Resource Requests and Limits

Requests define the resources Kubernetes uses for scheduling.

Limits define the maximum resource consumption allowed for a container.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sre-web-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: sre-web-app
  template:
    metadata:
      labels:
        app: sre-web-app
    spec:
      containers:
        - name: web
          image: nginx:latest
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
```

Save as `deployment.yaml`.

Apply:

```bash
kubectl apply -f deployment.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get pods
kubectl describe pod POD_NAME
```

This example uses an illustrative resource configuration. Production values should be selected using workload measurements.

## 9. Kubernetes Horizontal Pod Autoscaler

HPA automatically adjusts the number of Pod replicas based on configured metrics.

Example:

```bash
kubectl autoscale deployment sre-web-app --cpu-percent=70 --min=2 --max=10
```

Check:

```bash
kubectl get hpa
kubectl describe hpa sre-web-app
```

Requirements:
- Metrics Server or a compatible metrics API.
- CPU requests configured for the containers.
- Sufficient cluster capacity.

## 10. Performance Troubleshooting Scenarios

### Scenario 1: High CPU Usage

Commands:

```bash
top
ps aux --sort=-%cpu | head
```

Investigation:
1. Identify high CPU processes.
2. Check recent traffic changes.
3. Inspect application logs.
4. Review CPU limits.
5. Identify inefficient operations.

### Scenario 2: High Memory Usage

Commands:

```bash
free -h
docker stats
```

Kubernetes:

```bash
kubectl top pods -A
```

Investigation:
1. Identify memory-consuming processes.
2. Check memory limits.
3. Inspect application behavior.
4. Investigate possible memory leaks.
5. Review OOMKilled events.

### Scenario 3: High Disk Usage

Commands:

```bash
df -h
du -sh /*
```

Investigation:
1. Identify large directories.
2. Review log growth.
3. Check temporary files.
4. Review storage retention policies.
5. Perform only safe, verified cleanup.

### Scenario 4: High Application Latency

Investigate:
- Application logs.
- CPU and memory utilization.
- Database response times.
- Network latency.
- Request volume.
- External dependencies.

## 11. Capacity Planning Process

1. Collect historical metrics.
2. Understand current workload.
3. Identify resource bottlenecks.
4. Estimate future traffic.
5. Calculate required capacity.
6. Test scaling behavior.
7. Monitor resource consumption.
8. Review capacity regularly.

## 12. Capacity Planning Best Practices

- Monitor CPU, memory, disk, and network.
- Track application latency and throughput.
- Avoid arbitrary resource limits.
- Configure autoscaling carefully.
- Maintain sufficient capacity headroom.
- Test performance under representative workloads.
- Review historical usage trends.
- Monitor cloud infrastructure costs.

## 13. Interview Questions

### Q1. What is capacity planning?

Estimating infrastructure resources needed to support current and future workloads.

### Q2. What is vertical scaling?

Increasing resources such as CPU or memory on an existing machine.

### Q3. What is horizontal scaling?

Adding more application instances or machines to distribute workload.

### Q4. What is CPU utilization?

The percentage of CPU processing capacity currently being used.

### Q5. What is application latency?

The time taken for an application to respond to a request.

### Q6. What is throughput?

The amount of work processed during a defined period, such as requests per second.

### Q7. What is Kubernetes HPA?

Horizontal Pod Autoscaler automatically changes the number of Pod replicas based on configured metrics.

### Q8. What is the difference between requests and limits?

Requests are used for scheduling resource allocation. Limits define the maximum resource consumption allowed for a container.

### Q9. What causes OOMKilled?

A container can be terminated when it exceeds its memory limit or encounters an out-of-memory condition.

### Q10. How do you troubleshoot high CPU usage?

Identify resource-consuming processes, inspect logs, analyze traffic, review resource limits, and investigate application bottlenecks.

## 14. Project Documentation Status

This guide provides performance monitoring commands, Prometheus queries, Kubernetes resource configuration, and capacity planning concepts.

The examples are documentation and practice references. Performance benchmarks and autoscaling results should only be marked completed after executing and verifying the tests.

**End of SRE Performance Monitoring and Capacity Planning Guide**
