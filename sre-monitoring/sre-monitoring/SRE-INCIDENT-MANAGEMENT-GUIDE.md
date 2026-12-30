# SRE Incident Management and RCA Guide

## 1. Introduction

Incident Management is the process of identifying, responding to, resolving, and learning from service disruptions.

The main goals are:
- Restore service quickly.
- Minimize customer impact.
- Communicate incident status.
- Identify root causes.
- Prevent similar incidents.

## 2. Incident Severity Levels

| Severity | Description | Example |
|---|---|---|
| SEV1 | Critical service outage | Entire application unavailable |
| SEV2 | Major service degradation | Important functionality unavailable |
| SEV3 | Partial impact | Some users experiencing errors |
| SEV4 | Minor issue | Non-critical warning or defect |

Severity definitions and response targets should be agreed upon by the organization.

## 3. Incident Response Lifecycle

### Step 1: Detection

Identify incidents through:
- Prometheus alerts.
- Grafana dashboards.
- Application logs.
- Customer reports.
- Health checks.

### Step 2: Acknowledgement

The responsible engineer acknowledges the incident and begins investigation.

### Step 3: Investigation

Check application and infrastructure health.

Linux commands:

```bash
uptime
free -h
df -h
top
ps aux
```

Docker commands:

```bash
docker ps -a
docker logs container_name
docker stats
```

Kubernetes commands:

```bash
kubectl get pods -A
kubectl get nodes
kubectl get events
kubectl describe pod POD_NAME
kubectl logs POD_NAME
```

### Step 4: Mitigation

Take a safe action to restore service.

Examples:
- Restart an unhealthy service when appropriate.
- Roll back a faulty application release.
- Scale application replicas if capacity is the issue.
- Correct a verified configuration problem.

Always assess the risk before changing production resources.

### Step 5: Verification

Confirm:
- Application endpoint is responding.
- Pods are healthy.
- Error rate has returned to normal.
- CPU and memory usage are stable.
- Monitoring alerts have recovered.

### Step 6: Communication

Keep stakeholders updated about:
- Incident impact.
- Investigation progress.
- Mitigation performed.
- Current service status.
- Next actions.

### Step 7: Post-Incident Review

Document the timeline, root cause, impact, recovery, and preventive actions.

## 4. Root Cause Analysis (RCA)

RCA identifies the underlying technical or process failure that caused an incident.

### Example Scenario

**Incident:** Web application became unavailable.

**Possible investigation findings:**
- A new application release was deployed.
- Application Pods failed their readiness checks.
- The previous version was healthy.
- Rolling back the release restored service.

**Root cause:** A configuration issue in the new release caused application startup failures.

**Corrective actions:**
1. Validate configuration before deployment.
2. Add automated deployment health checks.
3. Improve readiness probe configuration.
4. Add alerts for unavailable replicas.
5. Document the rollback procedure.

This is an illustrative scenario, not a claim that this incident occurred in the project.

## 5. Sample Incident Report

### Incident: Application Unavailable

| Field | Details |
|---|---|
| Incident ID | INC-001 (sample) |
| Severity | SEV2 (example) |
| Service | Web Application |
| Detection | Monitoring alert |
| Impact | Application unavailable |
| Root cause | Configuration issue (example) |
| Mitigation | Rollback (example) |
| Status | Sample resolved incident |

### Incident Timeline

| Event | Description |
|---|---|
| Detection | Availability alert triggered |
| Investigation | Application logs reviewed |
| Diagnosis | Configuration issue identified |
| Mitigation | Previous release restored |
| Verification | Health checks passed |
| Review | Preventive actions documented |

All entries above are illustrative and should be replaced with actual timestamps and evidence when recording a real incident.

## 6. Postmortem Template

### Incident Summary
[Describe what happened.]

### Customer Impact
[Describe affected users and services.]

### Detection Method
[Explain how the incident was detected.]

### Timeline
[Record actual timestamps and actions.]

### Root Cause
[Explain the verified technical cause.]

### Resolution
[Describe the actual recovery steps.]

### What Went Well?
[Record effective response actions.]

### What Could Be Improved?
[Record gaps in detection, response, or recovery.]

### Preventive Actions

| Action | Priority | Status |
|---|---|---|
| Add application health checks | High | Pending |
| Improve alerting | High | Pending |
| Validate deployment configuration | Medium | Pending |
| Document rollback process | Medium | Pending |

## 7. Monitoring and Alerting

Useful Prometheus queries:

### Check target availability

```promql
up
```

### Check CPU utilization

```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

### Check available memory percentage

```promql
100 * (
  node_memory_MemAvailable_bytes /
  node_memory_MemTotal_bytes
)
```

Alerts should be based on meaningful service impact, not just isolated metric spikes.

## 8. Incident Management Best Practices

1. Prioritize restoring service.
2. Communicate clearly and regularly.
3. Avoid unverified production changes.
4. Preserve relevant logs and evidence.
5. Use rollback procedures when appropriate.
6. Document actual incident timelines.
7. Conduct blameless postmortems.
8. Track preventive actions until completion.

## 9. Interview Questions

### Q1. What is incident management?
The structured process of detecting, responding to, resolving, and reviewing service disruptions.

### Q2. What is an RCA?
Root Cause Analysis identifies the underlying cause of an incident.

### Q3. What is a blameless postmortem?
A review focused on understanding system and process failures rather than blaming individuals.

### Q4. What is the difference between mitigation and resolution?
Mitigation reduces immediate impact. Resolution addresses the issue so the service can operate correctly.

### Q5. What is an incident timeline?
A chronological record of detection, investigation, decisions, mitigation, and recovery.

### Q6. How do you reduce repeated incidents?
Improve monitoring, automate checks, fix root causes, test recovery procedures, and track preventive actions.

## 10. Project Documentation Status

This guide provides incident response procedures and sample templates for the  SRE portfolio project.

Actual production incident experience should only be documented when supported by real incident evidence.

**End of Incident Management Guide**
