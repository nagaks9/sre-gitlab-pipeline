# SRE Project Architecture – AWS EKS Deployment

## 1. Project Overview

This project demonstrates an end-to-end Site Reliability Engineering (SRE) workflow using Docker, GitLab CI/CD, AWS, Kubernetes (EKS), Prometheus, and Grafana.

The application is developed and managed from a Windows workstation and designed for deployment to AWS EKS.

### Project Objectives

- Build and containerize a web application using Docker.
- Automate image builds using GitLab CI/CD.
- Store container images in GitLab Container Registry.
- Deploy the application to Amazon EKS.
- Monitor application and infrastructure metrics.
- Implement Kubernetes health checks and resource limits.
- Practice troubleshooting, reliability, and recovery procedures.

## 2. Architecture

### High-Level Architecture

```text
Windows Workstation
       |
       | Git Push
       v
GitLab Repository
       |
       v
GitLab CI/CD Pipeline
       |
       | Build and Test
       v
Docker Image
       |
       v
GitLab Container Registry
       |
       | Pull Image
       v
AWS EKS Cluster
       |
       +---- Kubernetes Deployment
       |          |
       |          v
       |      Application Pods
       |
       +---- Kubernetes Service
       |
       +---- Prometheus
       |
       +---- Grafana
```

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Windows 11 | Development workstation |
| PowerShell | Command-line operations |
| Docker | Containerization |
| GitLab | Source code management |
| GitLab CI/CD | Pipeline automation |
| GitLab Registry | Container image storage |
| AWS | Cloud infrastructure |
| Amazon EKS | Managed Kubernetes |
| kubectl | Kubernetes management |
| Helm | Kubernetes package management |
| Prometheus | Metrics collection |
| Grafana | Monitoring dashboards |

## 4. Windows Environment Setup

Install the following tools:

- Docker Desktop
- AWS CLI
- kubectl
- eksctl
- Git
- Helm

Verify installation:

```powershell
docker --version
aws --version
kubectl version --client
eksctl version
git --version
helm version
```

## 5. AWS Authentication

Configure AWS CLI:

```powershell
aws configure
```

Provide the required AWS access credentials securely.

Verify AWS identity:

```powershell
aws sts get-caller-identity
```

Never commit AWS access keys, secret keys, or tokens to GitHub.

Use an IAM role or other approved short-lived credentials where possible.

## 6. AWS Infrastructure Architecture

The planned AWS environment includes:

- AWS VPC
- Public and private subnets across multiple Availability Zones
- Internet Gateway
- NAT Gateway where required
- IAM roles and policies
- Amazon EKS control plane
- Kubernetes worker nodes
- Application load balancer or Kubernetes LoadBalancer Service

### Infrastructure Considerations

- Run application workloads in private subnets where practical.
- Restrict access to the Kubernetes API endpoint.
- Use least-privilege IAM permissions.
- Configure appropriate security groups.
- Enable control-plane logging.
- Plan backups and disaster recovery.

## 7. Create an EKS Cluster

Install and configure eksctl before proceeding.

Example cluster creation:

```powershell
eksctl create cluster `
  --name beginner-sre-cluster `
  --region us-east-1 `
  --nodes 2 `
  --node-type t3.medium `
  --managed
```

Note: This is an example configuration. Review AWS pricing, quotas, networking, IAM, and security before creating resources.

Update kubeconfig:

```powershell
aws eks update-kubeconfig `
  --region us-east-1 `
  --name beginner-sre-cluster
```

Verify cluster connectivity:

```powershell
kubectl cluster-info
kubectl get nodes
kubectl get namespaces
```

## 8. Container Image Management

Build the Docker image:

```powershell
docker build -t sre-docker-app .
```

Tag the image for GitLab Container Registry:

```powershell
docker tag sre-docker-app:latest `
  registry.gitlab.com/nagaks/sre-gitlab-pipeline/sre-docker-app:latest
```

Authenticate securely:

```powershell
docker login registry.gitlab.com
```

Push the image:

```powershell
docker push registry.gitlab.com/nagaks/sre-gitlab-pipeline/sre-docker-app:latest
```

For production, use immutable image tags such as commit SHA rather than relying only on `latest`.

## 9. Kubernetes Application Deployment

Create a namespace:

```powershell
kubectl create namespace sre-app
```

### Private Registry Authentication

Create a Kubernetes image pull secret:

```powershell
kubectl create secret docker-registry gitlab-registry-secret `
  --namespace sre-app `
  --docker-server=registry.gitlab.com `
  --docker-username=YOUR_REGISTRY_USERNAME `
  --docker-password=YOUR_REGISTRY_TOKEN `
  --docker-email=YOUR_EMAIL
```

Use a dedicated, least-privilege registry token. Do not store the actual token in this documentation or GitHub.

### Deployment Manifest

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sre-web-app
  namespace: sre-app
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
      imagePullSecrets:
        - name: gitlab-registry-secret
      containers:
        - name: sre-web-app
          image: registry.gitlab.com/nagaks/sre-gitlab-pipeline/sre-docker-app:latest
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 15
            periodSeconds: 20
```

Apply the deployment:

```powershell
kubectl apply -f deployment.yaml
```

Verify:

```powershell
kubectl get deployments -n sre-app
kubectl get pods -n sre-app
kubectl describe deployment sre-web-app -n sre-app
```

## 10. Kubernetes Service

Create `service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: sre-web-service
  namespace: sre-app
spec:
  type: LoadBalancer
  selector:
    app: sre-web-app
  ports:
    - port: 80
      targetPort: 80
```

Apply:

```powershell
kubectl apply -f service.yaml
```

Check the service:

```powershell
kubectl get svc -n sre-app
```

The external address may take time to become available. Access the application using the provisioned load balancer address after it is ready.

For a temporary test without a public load balancer:

```powershell
kubectl port-forward `
  service/sre-web-service 8080:80 `
  -n sre-app
```

Open:

`http://localhost:8080`

## 11. Monitoring Architecture

Prometheus collects metrics and Grafana displays dashboards.

```text
Kubernetes Cluster
       |
       +---- Application Metrics
       |
       +---- Node Metrics
       |
       v
   Prometheus
       |
       v
     Grafana
       |
       v
   SRE Dashboards
```

For an EKS environment, deploy monitoring using a supported Helm chart, such as kube-prometheus-stack.

Add the Helm repository:

```powershell
helm repo add prometheus-community `
  https://prometheus-community.github.io/helm-charts

helm repo update
```

Create monitoring namespace:

```powershell
kubectl create namespace monitoring
```

Install monitoring stack:

```powershell
helm install monitoring `
  prometheus-community/kube-prometheus-stack `
  --namespace monitoring
```

Verify:

```powershell
kubectl get pods -n monitoring
kubectl get services -n monitoring
```

Access Grafana through port forwarding:

```powershell
kubectl port-forward `
  service/monitoring-grafana 3000:80 `
  -n monitoring
```

Open:

`http://localhost:3000`

Use the chart-generated credentials and change default credentials before production use.

## 12. SRE Monitoring Metrics

Monitor the following:

### Infrastructure Metrics

- CPU utilization
- Memory utilization
- Disk utilization
- Network traffic
- Node health

### Kubernetes Metrics

- Pod restarts
- Pod availability
- Deployment replicas
- Container resource usage
- Node readiness

### Application Metrics

- HTTP request rate
- HTTP error rate
- Response latency
- Application availability

Example PromQL:

CPU usage:

```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

Pod restart count:

```promql
kube_pod_container_status_restarts_total
```

Node memory availability:

```promql
node_memory_MemAvailable_bytes
```

## 13. High Availability and Reliability

Recommended production design:

- Multiple Availability Zones.
- Multiple application replicas.
- Kubernetes readiness and liveness probes.
- CPU and memory requests and limits.
- Horizontal Pod Autoscaler.
- Pod disruption budgets.
- Rolling deployments.
- Application load balancing.
- Centralized monitoring and alerting.

Example HPA:

```powershell
kubectl autoscale deployment sre-web-app `
  --cpu-percent=70 `
  --min=2 `
  --max=5 `
  -n sre-app
```

Verify:

```powershell
kubectl get hpa -n sre-app
```

## 14. Security Best Practices

- Follow least-privilege IAM policies.
- Store secrets in approved secret-management services.
- Avoid committing credentials to GitHub.
- Use private container registries.
- Scan container images for vulnerabilities.
- Use immutable image tags.
- Restrict Kubernetes RBAC permissions.
- Apply network policies where supported.
- Keep Kubernetes and container images updated.
- Enable audit and monitoring logs.

## 15. Troubleshooting Commands

Check nodes:

```powershell
kubectl get nodes
```

Check pods:

```powershell
kubectl get pods -n sre-app
```

View application logs:

```powershell
kubectl logs deployment/sre-web-app -n sre-app
```

Describe a pod:

```powershell
kubectl describe pod POD_NAME -n sre-app
```

Check events:

```powershell
kubectl get events -n sre-app `
  --sort-by=.metadata.creationTimestamp
```

Check AWS identity:

```powershell
aws sts get-caller-identity
```

Check EKS clusters:

```powershell
aws eks list-clusters --region us-east-1
```

## 16. Cost Management

AWS EKS and its supporting resources can generate charges.

Before creating infrastructure:

- Review EKS pricing.
- Review EC2 worker-node costs.
- Review NAT Gateway and load balancer charges.
- Monitor storage and data transfer.
- Set AWS Budgets alerts.
- Delete unused resources after practice.

## 17. Cleanup Procedure

Delete the Kubernetes application:

```powershell
kubectl delete namespace sre-app
```

Delete monitoring:

```powershell
helm uninstall monitoring -n monitoring
kubectl delete namespace monitoring
```

Delete the EKS cluster created using eksctl:

```powershell
eksctl delete cluster `
  --name beginner-sre-cluster `
  --region us-east-1
```

Verify in the AWS console that associated resources have been removed and no unexpected billable resources remain.

## 18. Project Completion Criteria

- Docker application builds successfully.
- GitLab CI/CD builds and pushes the image.
- AWS authentication works.
- EKS cluster is accessible.
- Kubernetes application deployment is healthy.
- Service provides application access.
- Prometheus collects metrics.
- Grafana displays dashboards.
- Application health checks work.
- Troubleshooting procedures are documented.
- Security and cost controls are reviewed.

## 19. Project Status

This document describes the intended AWS EKS architecture and implementation procedure.

Previously completed work includes local Docker execution, GitLab CI/CD pipeline execution, container registry push, local container deployment, and local Prometheus/Grafana monitoring.

AWS EKS deployment steps in this document are planned implementation steps and must be executed and verified before claiming cloud deployment completion.

## 20. Conclusion

This project provides a foundation for practical SRE engineering through containerization, CI/CD automation, cloud infrastructure, Kubernetes orchestration, monitoring, reliability engineering, and operational troubleshooting.

It demonstrates how an SRE engineer can design, deploy, monitor, and maintain reliable application infrastructure.
