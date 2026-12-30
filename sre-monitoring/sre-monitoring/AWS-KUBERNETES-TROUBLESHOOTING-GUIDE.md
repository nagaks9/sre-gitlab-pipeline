# AWS and Kubernetes Troubleshooting Guide
##  SRE Project

## 1. Introduction

This guide covers basic troubleshooting procedures for AWS infrastructure and Kubernetes applications.

Topics:
- AWS CLI connectivity
- IAM permissions
- VPC networking
- EKS cluster connectivity
- Kubernetes Pods and Deployments
- Services and Load Balancers
- Application logs
- Health checks

**Project status:** This is a troubleshooting reference guide. AWS EKS commands must be executed against a configured AWS account and cluster before recording them as verified.

---

## 2. AWS CLI Troubleshooting

### Check AWS CLI installation

Windows PowerShell:

```powershell
aws --version
```

### Check configured identity

```powershell
aws sts get-caller-identity
```

This displays the identity associated with the active AWS credentials.

### Check AWS region

```powershell
aws configure get region
```

### Common problems

| Problem | Possible cause | Troubleshooting |
|---|---|---|
| Command not found | AWS CLI not installed or PATH issue | Install AWS CLI and reopen PowerShell |
| AccessDenied | Insufficient IAM permissions | Review IAM policy and role |
| Unable to locate credentials | Credentials not configured | Configure an approved authentication method |
| Incorrect region | Wrong AWS region | Check configured region |

Never store AWS access keys or secrets in GitHub documentation.

---

## 3. AWS IAM Troubleshooting

IAM controls access to AWS services and resources.

### Common IAM issues

- Missing permissions.
- Incorrect role trust relationship.
- Expired temporary credentials.
- Incorrect identity or profile.
- Missing EKS access permissions.

### Check current identity

```powershell
aws sts get-caller-identity
```

### Troubleshooting steps

1. Identify the active AWS identity.
2. Check the IAM role or user permissions.
3. Review the role trust policy.
4. Verify the required service permissions.
5. Use least-privilege access.

Do not solve permission errors by granting unrestricted administrator access.

---

## 4. AWS VPC Networking Troubleshooting

A VPC provides an isolated network for AWS resources.

### Important components

- VPC
- Public subnets
- Private subnets
- Route tables
- Internet Gateway
- NAT Gateway
- Security Groups
- Network ACLs

### Troubleshooting checklist

1. Confirm the resource is in the expected VPC.
2. Verify subnet configuration.
3. Check route table associations.
4. Review Security Group inbound and outbound rules.
5. Check Network ACL rules.
6. Verify DNS settings.
7. Confirm required network connectivity.

### Common scenarios

| Problem | Possible cause |
|---|---|
| EC2 cannot access internet | Missing route or NAT/Internet Gateway |
| Application unreachable | Security Group or routing issue |
| Private subnet cannot download packages | NAT Gateway or egress issue |
| DNS resolution fails | DNS configuration or resolver issue |

Do not open all ports to the internet as a troubleshooting shortcut.

---

## 5. Amazon EKS Troubleshooting

Amazon EKS is AWS's managed Kubernetes service.

### Verify AWS identity

```powershell
aws sts get-caller-identity
```

### Update kubeconfig

Replace the example values with your actual cluster name and AWS region:

```powershell
aws eks update-kubeconfig --region us-east-1 --name beginner-sre-cluster
```

### Verify cluster connectivity

```powershell
kubectl cluster-info
kubectl get nodes
```

### Common errors

| Error | Possible cause |
|---|---|
| Unauthorized | Kubernetes access or IAM mapping issue |
| Timeout | Network connectivity or cluster endpoint issue |
| No resources found | Wrong namespace or no deployed resources |
| Unable to connect | Incorrect kubeconfig or unavailable endpoint |

### Troubleshooting steps

1. Verify AWS credentials.
2. Verify the AWS region.
3. Check the EKS cluster status.
4. Update kubeconfig.
5. Check cluster endpoint accessibility.
6. Review IAM and Kubernetes access permissions.

---

## 6. Kubernetes Pod Troubleshooting

### List Pods

```powershell
kubectl get pods -A
```

### Describe a Pod

```powershell
kubectl describe pod POD_NAME -n NAMESPACE
```

### Check Pod logs

```powershell
kubectl logs POD_NAME -n NAMESPACE
```

### Check previous container logs

```powershell
kubectl logs POD_NAME -n NAMESPACE --previous
```

### Common Pod states

| State | Meaning | Possible action |
|---|---|---|
| Pending | Pod is waiting for scheduling | Check events and available resources |
| CrashLoopBackOff | Container repeatedly exits | Inspect logs and startup configuration |
| ImagePullBackOff | Image pull failed | Verify image name, registry access, and credentials |
| Running | Pod is running | Check readiness and application health |
| OOMKilled | Container exceeded memory limit | Investigate memory usage and limits |

### CrashLoopBackOff troubleshooting

```powershell
kubectl describe pod POD_NAME -n NAMESPACE
kubectl logs POD_NAME -n NAMESPACE --previous
kubectl get events -n NAMESPACE
```

Investigate application errors, startup commands, environment variables, and resource limits.

---

## 7. Kubernetes Deployment Troubleshooting

### Check deployments

```powershell
kubectl get deployments -n NAMESPACE
```

### Check rollout status

```powershell
kubectl rollout status deployment/DEPLOYMENT_NAME -n NAMESPACE
```

### View rollout history

```powershell
kubectl rollout history deployment/DEPLOYMENT_NAME -n NAMESPACE
```

### Roll back a deployment

```powershell
kubectl rollout undo deployment/DEPLOYMENT_NAME -n NAMESPACE
```

Only execute rollback after confirming that the previous revision is safe and appropriate.

---

## 8. Kubernetes Service Troubleshooting

### List Services

```powershell
kubectl get services -A
```

### Describe a Service

```powershell
kubectl describe service SERVICE_NAME -n NAMESPACE
```

### Check EndpointSlices

```powershell
kubectl get endpointslices -n NAMESPACE
```

### Common issues

- Incorrect Service selector.
- No healthy matching Pods.
- Incorrect targetPort.
- Application not listening on expected port.
- Network policy restrictions.

A Service may exist but still fail to route traffic if it has no healthy endpoints.

---

## 9. Kubernetes LoadBalancer Troubleshooting

### Check LoadBalancer status

```powershell
kubectl get svc -n NAMESPACE
```

### Describe the Service

```powershell
kubectl describe svc SERVICE_NAME -n NAMESPACE
```

### Common problems

| Problem | Possible cause |
|---|---|
| External IP pending | Cloud load balancer provisioning issue |
| Connection timeout | Security Group or network issue |
| HTTP 503 | No healthy backend endpoints |
| Health check failure | Incorrect health check configuration |

For EKS, also review the AWS Load Balancer Controller configuration and its logs when applicable.

---

## 10. Kubernetes Resource Troubleshooting

### Check CPU and memory

```powershell
kubectl top nodes
kubectl top pods -A
```

These commands require the Kubernetes Metrics Server to be available.

### Inspect resource configuration

```powershell
kubectl describe pod POD_NAME -n NAMESPACE
```

Investigate:
- CPU requests and limits.
- Memory requests and limits.
- Node capacity.
- Pod scheduling events.
- OOMKilled events.

---

## 11. Application Health Check Troubleshooting

Kubernetes supports:

### Liveness Probe
Checks whether the application should continue running.

### Readiness Probe
Checks whether the application is ready to receive traffic.

### Startup Probe
Provides additional startup time for slow-starting applications.

Troubleshooting steps:

1. Inspect Pod events.
2. Check probe path and port.
3. Verify the application is listening.
4. Check startup duration.
5. Review application logs.
6. Adjust probe settings based on actual application behavior.

---

## 12. Practical Troubleshooting Scenarios

### Scenario 1: Pod is in ImagePullBackOff

Possible causes:
- Incorrect image path.
- Image tag does not exist.
- Private registry authentication missing.

Commands:

```powershell
kubectl describe pod POD_NAME -n NAMESPACE
kubectl get secrets -n NAMESPACE
```

Verify registry credentials and the Pod's image pull configuration. Do not display or commit registry passwords.

### Scenario 2: Application returns HTTP 503

Possible causes:
- No ready Pods.
- Incorrect Service selector.
- Application health check failure.
- Load balancer backend health issue.

Commands:

```powershell
kubectl get pods -n NAMESPACE
kubectl get svc -n NAMESPACE
kubectl get endpointslices -n NAMESPACE
```

### Scenario 3: Pod is Pending

Possible causes:
- Insufficient node resources.
- Node selector mismatch.
- Taints and tolerations mismatch.
- Persistent volume issue.

Command:

```powershell
kubectl describe pod POD_NAME -n NAMESPACE
```

### Scenario 4: EKS cluster is unreachable

Check:

```powershell
aws sts get-caller-identity
kubectl config current-context
kubectl cluster-info
```

Verify credentials, kubeconfig, endpoint accessibility, and EKS permissions.

---

## 13. SRE Troubleshooting Workflow

Follow a consistent process:

1. Detect the issue.
2. Understand customer impact.
3. Check service health.
4. Collect logs and metrics.
5. Identify the likely cause.
6. Select a safe mitigation.
7. Restore service.
8. Verify recovery.
9. Document findings.
10. Create preventive actions.

---

## 14. Interview Questions

### Q1. What is Amazon EKS?
Amazon EKS is a managed Kubernetes service provided by AWS.

### Q2. What is ImagePullBackOff?
It is a Kubernetes Pod status indicating that the container image could not be pulled successfully.

### Q3. What is CrashLoopBackOff?
It indicates that a container is repeatedly starting and exiting, with Kubernetes applying increasing restart delays.

### Q4. How do you troubleshoot a Pending Pod?
Use `kubectl describe pod` and inspect scheduling events, resource availability, node selectors, and storage requirements.

### Q5. What is a Kubernetes Service?
It provides a stable network endpoint to access a group of Pods.

### Q6. What is a Security Group?
An AWS virtual firewall controlling inbound and outbound traffic for associated resources.

### Q7. What is the difference between a public and private subnet?
A public subnet has a route to an Internet Gateway. A private subnet does not have a direct route to an Internet Gateway.

### Q8. How do you check Kubernetes resource usage?
Use `kubectl top pods` and `kubectl top nodes` when Metrics Server is available.

---

## 15. Project Status and Evidence

This guide contains AWS and Kubernetes troubleshooting commands and illustrative scenarios.

Do not mark AWS EKS troubleshooting as practically completed until:
- An AWS account and EKS cluster are configured.
- Commands are executed successfully.
- Actual troubleshooting results are recorded.
- Relevant evidence is captured.

**End of AWS and Kubernetes Troubleshooting Guide**
