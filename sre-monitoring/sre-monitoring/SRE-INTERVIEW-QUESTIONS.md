# SRE Interview Questions and Answers
## SRE Project – Interview Preparation

## 1. Site Reliability Engineering (SRE)

### Q1. What is SRE?
Site Reliability Engineering is an engineering approach that applies software engineering practices to IT operations to improve system reliability, availability, performance, and scalability.

### Q2. What does an SRE engineer do?
- Monitor application and infrastructure health.
- Troubleshoot production incidents.
- Automate repetitive operational tasks.
- Maintain reliability and availability.
- Improve deployment and recovery processes.
- Monitor SLIs, SLOs, and error budgets.

### Q3. What is the difference between DevOps and SRE?
DevOps is a set of practices that improves collaboration between development and operations. SRE applies engineering principles and measurable reliability targets to operate services.

### Q4. What is an SLA?
Service Level Agreement is a formal agreement between a service provider and customer defining expected service availability and support commitments.

### Q5. What is an SLI?
Service Level Indicator is a measurable metric used to evaluate service reliability, such as availability, latency, or error rate.

### Q6. What is an SLO?
Service Level Objective is a target for an SLI over a defined period.

Example: 99.9% successful requests over a rolling 30-day period.

### Q7. What is an incident?
An incident is an unexpected event that affects application availability, performance, security, or functionality.

### Q8. What is RCA?
Root Cause Analysis is the process of identifying the underlying cause of an incident and documenting corrective and preventive actions.

---

## 2. Linux Fundamentals

### Q9. How do you check system uptime?
```bash
uptime
```

### Q10. How do you check memory usage?
```bash
free -h
```

### Q11. How do you check disk usage?
```bash
df -h
```

### Q12. How do you check running processes?
```bash
ps aux
```

### Q13. How do you monitor processes in real time?
```bash
top
```

### Q14. How do you check a directory's size?
```bash
du -sh /path/to/directory
```

### Q15. How do you check file permissions?
```bash
ls -l
```

### Q16. How do you change file permissions?
```bash
chmod 755 filename
```

### Q17. How do you search for a process?
```bash
ps aux | grep nginx
```

### Q18. How do you check system logs?
```bash
journalctl -xe
```

Note: `journalctl` is available on systems using systemd.

---

## 3. Networking and DNS

### Q19. What is DNS?
Domain Name System translates domain names into IP addresses.

### Q20. What is an IP address?
An IP address is a network address used to identify a device or interface on an IP network.

### Q21. What is the difference between TCP and UDP?
- TCP provides connection-oriented, reliable delivery.
- UDP provides connectionless delivery with lower protocol overhead.

### Q22. What is a port?
A port identifies a network service or application endpoint on a host.

Examples:
- HTTP: 80
- HTTPS: 443
- SSH: 22
- DNS: 53

### Q23. How do you test connectivity?
```bash
ping google.com
```

### Q24. How do you check DNS resolution?
```bash
nslookup google.com
```

### Q25. How do you check an HTTP endpoint?
```bash
curl -I https://example.com
```

### Q26. What is a firewall?
A firewall controls network traffic based on configured security rules.

### Q27. What would you check if an application is unreachable?
1. Check whether the application is running.
2. Check application logs.
3. Verify the listening port.
4. Test network connectivity.
5. Check firewall and security group rules.
6. Verify DNS resolution.
7. Check load balancer and routing configuration if applicable.

---

## 4. Docker and Containers

### Q28. What is Docker?
Docker is a platform used to build, package, and run applications in containers.

### Q29. What is a Docker image?
A Docker image is a packaged template containing application code, dependencies, and configuration needed to create containers.

### Q30. What is a container?
A container is a running instance of an image.

### Q31. What is a Dockerfile?
A Dockerfile contains instructions for building a Docker image.

### Q32. What is the difference between an image and a container?
An image is the packaged template. A container is the running instance created from that image.

### Q33. How do you build an image?
```bash
docker build -t sre-docker-app .
```

### Q34. How do you list running containers?
```bash
docker ps
```

### Q35. How do you list all containers?
```bash
docker ps -a
```

### Q36. How do you check container logs?
```bash
docker logs container_name
```

### Q37. How do you stop a container?
```bash
docker stop container_name
```

### Q38. How do you remove a container?
```bash
docker rm container_name
```

### Q39. What is Docker port mapping?
Port mapping connects a host port to a container port.

Example:
```bash
docker run -d -p 8080:80 nginx
```

Host port 8080 forwards traffic to container port 80.

### Q40. What is Docker Registry?
A Docker Registry stores and distributes container images. Examples include Docker Hub and GitLab Container Registry.

---

## 5. Git and GitLab CI/CD

### Q41. What is Git?
Git is a distributed version control system used to track source code changes.

### Q42. What is GitLab?
GitLab is a platform that supports source code management, collaboration, CI/CD pipelines, and container registries.

### Q43. What is CI/CD?
- Continuous Integration: automatically builds and tests code changes.
- Continuous Delivery/Deployment: automates preparing or releasing changes to an environment.

### Q44. What is a GitLab pipeline?
A pipeline is an automated workflow containing jobs organized into stages.

### Q45. What is a GitLab Runner?
A GitLab Runner executes CI/CD jobs defined in a pipeline.

### Q46. What are pipeline stages?
Stages organize jobs into execution phases.

Example:
- Build
- Test
- Deploy

### Q47. What is the purpose of `.gitlab-ci.yml`?
It defines the pipeline stages, jobs, scripts, variables, and execution rules for GitLab CI/CD.

### Q48. How do you check Git status?
```bash
git status
```

### Q49. How do you commit changes?
```bash
git add .
git commit -m "Update project documentation"
```

### Q50. How do you push changes?
```bash
git push origin main
```

---

## 6. Prometheus and Grafana

### Q51. What is Prometheus?
Prometheus is an open-source monitoring and alerting toolkit that collects and stores time-series metrics.

### Q52. What is Grafana?
Grafana is a visualization and observability platform used to create dashboards and explore metrics.

### Q53. What is Node Exporter?
Node Exporter exposes system metrics for Prometheus to scrape.

### Q54. What is PromQL?
PromQL is the query language used to retrieve and calculate Prometheus metrics.

### Q55. What does the `up` query show?
```promql
up
```
It indicates whether a configured scrape target is reachable:
- 1 = scrape successful
- 0 = scrape unsuccessful

### Q56. How do you calculate CPU utilization?
```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

### Q57. What is the difference between monitoring and alerting?
Monitoring observes system health and metrics. Alerting notifies responsible teams when configured conditions are met.

### Q58. What is a Grafana dashboard?
A dashboard is a collection of panels that visualize metrics, logs, or other observability data.

### Q59. Why are Prometheus targets showing DOWN?
Possible causes:
- Exporter is stopped.
- Incorrect target address.
- Network connectivity issue.
- Port is blocked.
- Incorrect scrape configuration.

---

## 7. AWS and Kubernetes Fundamentals

Note: These questions cover the planned AWS EKS architecture guide. They do not mean the project has already been deployed to AWS.

### Q60. What is AWS?
Amazon Web Services is a cloud computing platform that provides compute, storage, networking, databases, and other managed services.

### Q61. What is EC2?
EC2 provides virtual server instances in AWS.

### Q62. What is a VPC?
A Virtual Private Cloud is an isolated virtual network in AWS.

### Q63. What is IAM?
Identity and Access Management controls access to AWS resources through identities, roles, and policies.

### Q64. What is Amazon EKS?
Amazon Elastic Kubernetes Service is AWS's managed Kubernetes service.

### Q65. What is Kubernetes?
Kubernetes is a container orchestration platform used to deploy, scale, and manage containerized applications.

### Q66. What is a Pod?
A Pod is the smallest deployable unit in Kubernetes. It can contain one or more closely related containers.

### Q67. What is a Deployment?
A Deployment manages application Pods and supports rolling updates and replica management.

### Q68. What is a Kubernetes Service?
A Service provides a stable network endpoint for accessing a group of Pods.

### Q69. What is a Namespace?
A Namespace logically separates Kubernetes resources within a cluster.

### Q70. What is a ConfigMap?
A ConfigMap stores non-sensitive application configuration.

### Q71. What is a Kubernetes Secret?
A Secret stores sensitive configuration data. Appropriate encryption, access control, and secret-management practices are still required.

### Q72. What is a readiness probe?
A readiness probe determines whether a container is ready to receive traffic.

### Q73. What is a liveness probe?
A liveness probe checks whether a container is healthy enough to continue running.

### Q74. What is Horizontal Pod Autoscaling?
HPA automatically adjusts the number of Pod replicas based on configured metrics.

### Q75. How do you check Kubernetes Pods?
```bash
kubectl get pods -A
```

### Q76. How do you check Deployment status?
```bash
kubectl get deployments
```

### Q77. How do you troubleshoot a Pod?
```bash
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

## 8. Practical SRE Troubleshooting Scenarios

### Q78. Application is down. What do you do?

1. Confirm the incident and impact.
2. Check application availability.
3. Inspect application and infrastructure logs.
4. Check CPU, memory, disk, and network.
5. Identify the recent change if any.
6. Restore service using a safe rollback or recovery procedure.
7. Verify service health.
8. Document RCA and preventive actions.

### Q79. Docker container exits immediately. How do you troubleshoot?

```bash
docker ps -a
docker logs container_name
docker inspect container_name
```

Check the exit code, logs, entrypoint, configuration, and resource constraints.

### Q80. Prometheus target is DOWN. What do you check?

1. Confirm the exporter is running.
2. Check the target address and port.
3. Test connectivity from Prometheus.
4. Review `prometheus.yml`.
5. Check Prometheus target status and logs.

### Q81. CPU usage is high. What do you do?

```bash
top
ps aux --sort=-%cpu | head
```

Identify the process consuming CPU, check recent workload changes, review application logs, and take a controlled corrective action.

### Q82. Disk usage is 100%. What do you do?

```bash
df -h
du -sh /*
```

Identify the largest directories, investigate log growth and temporary files, and clean up only verified safe-to-delete files.

### Q83. Application deployment failed. What do you check?

- CI/CD pipeline logs.
- Container image availability.
- Environment variables and configuration.
- Kubernetes Pod events.
- Image pull errors.
- Application startup logs.
- Readiness and liveness probes.

### Q84. How do you prevent repeated incidents?

- Identify the root cause.
- Add monitoring and actionable alerts.
- Automate recurring manual operations.
- Improve deployment and rollback procedures.
- Document lessons learned.
- Track corrective actions.

---

## 9. Project-Based Interview Questions

### Q85. Explain SRE project.

I developed a beginner-level SRE portfolio project using Docker, GitLab CI/CD, GitLab Container Registry, Prometheus, Grafana, and Linux troubleshooting exercises.

I built and ran a Docker application locally, created a GitLab pipeline to build and push container images, and pulled the image from the registry to run it locally.

I also configured Prometheus, Grafana, and Node Exporter using Docker Compose and created a monitoring dashboard.

### Q86. What did your GitLab pipeline do?

The pipeline had Build, Test, and Deploy stages. The build job built and pushed the Docker image to GitLab Container Registry. The test and deploy jobs in the beginner pipeline were demonstration placeholders, not real automated testing or production deployment.

### Q87. Did you deploy the application to AWS EKS?

The AWS EKS architecture document describes a planned deployment approach and implementation steps. I will claim an AWS deployment only after provisioning the cluster, deploying the application, testing it, and collecting evidence.

### Q88. What monitoring did you implement?

I configured Prometheus to scrape Prometheus and Node Exporter metrics. I connected Grafana to Prometheus and created a dashboard to visualize CPU utilization.

### Q89. What did you learn from this project?

I gained practical exposure to:
- Docker image and container management.
- Git and GitLab CI/CD fundamentals.
- Container Registry operations.
- Linux commands and troubleshooting.
- Networking and DNS troubleshooting.
- Prometheus metrics collection.
- Grafana dashboard creation.
- AWS EKS and Kubernetes deployment concepts.

---

## 10. Important Interview Preparation Tips

1. Explain the architecture before explaining individual tools.
2. Describe only tasks you personally performed.
3. Be clear about the difference between local testing and cloud production deployment.
4. Explain commands and their output.
5. Practice troubleshooting scenarios, not only definitions.
6. Explain how you verified that a fix worked.
7. Discuss the lessons learned from failures.
8. Never claim production experience that you have not actually gained.

## Project Status

| Component | Status |
|---|---|
| Docker application | Completed locally |
| GitLab CI/CD | Pipeline executed |
| GitLab Container Registry | Image pushed and pulled |
| Local container deployment | Verified |
| Prometheus | Running locally |
| Grafana dashboard | Created locally |
| Linux practice | Completed in Ubuntu container |
| Networking and DNS practice | Documentation prepared |
| AWS EKS | Deployment guide prepared; actual deployment requires execution and verification |

**End of SRE Interview Preparation Guide**
