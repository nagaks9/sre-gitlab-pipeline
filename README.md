# SRE GitLab CI/CD and Monitoring Project

## Project Overview

This project demonstrates a practical Site Reliability Engineering (SRE) workflow using Docker, GitLab CI/CD, container registry, Linux troubleshooting, and monitoring technologies.

The project focuses on application containerization, automated image builds, deployment practices, infrastructure monitoring, and operational troubleshooting.

## Architecture Overview

```text
Developer Workstation (Windows)
          |
          v
     GitLab Repository
          |
          v
     GitLab CI/CD
          |
          v
    Docker Image Build
          |
          v
 GitLab Container Registry
          |
          v
   Local Container Deployment

Monitoring:
Prometheus --> Grafana
      |
  Node Exporter
```

## Technologies Used

| Technology                | Purpose                                   |
| ------------------------- | ----------------------------------------- |
| Docker                    | Application containerization              |
| GitLab                    | Source code management                    |
| GitLab CI/CD              | Pipeline automation                       |
| GitLab Container Registry | Docker image storage                      |
| Nginx                     | Web application server                    |
| Linux                     | System administration and troubleshooting |
| Prometheus                | Metrics collection                        |
| Grafana                   | Monitoring dashboards                     |
| Kubernetes / AWS EKS      | Cloud deployment architecture             |

## Project Features

- Created Docker images using Dockerfile.
- Containerized a web application using Nginx.
- Configured GitLab CI/CD pipeline.
- Automated Docker image build and registry push.
- Stored images in GitLab Container Registry.
- Pulled and deployed Docker containers locally.
- Configured Prometheus monitoring.
- Integrated Grafana with Prometheus.
- Practiced Linux system administration.
- Documented networking and DNS troubleshooting.
- Created AWS and Kubernetes deployment architecture documentation.
- Documented SRE incident management, backup, disaster recovery, and SLO concepts.

## Run the Application Locally

Build Docker image:

```powershell
docker build -t sre-docker-app .
```

Run the container:

```powershell
docker run -d -p 8080:80 --name sre-container sre-docker-app
```

Open the application:

[http://localhost:8080](http://localhost:8080)

## GitLab CI/CD Pipeline

The GitLab pipeline includes the following stages:

1. Build
2. Test
3. Deploy

The build stage builds and pushes the Docker image to GitLab Container Registry.

Note: The current test and deploy jobs are demonstration placeholders. They do not perform automated application testing or remote production deployment.

## Monitoring

The monitoring environment uses:

- Prometheus for metrics collection.
- Grafana for dashboards.
- Node Exporter for system metrics.

Local monitoring URLs:

- Prometheus: [http://localhost:9090](http://localhost:9090)
- Grafana: [http://localhost:3000](http://localhost:3000)

## Project Documentation

Detailed guides are available in the `sre-monitoring/sre-monitoring/` directory.

- Architecture documentation
- AWS Kubernetes troubleshooting
- DNS troubleshooting
- Docker troubleshooting
- Linux commands
- Linux networking commands
- Linux troubleshooting practice
- Backup and disaster recovery
- Incident management
- SRE interview questions
- Performance and capacity planning
- SLI, SLO, SLA and error budgets
- Monitoring troubleshooting

## AWS and Kubernetes Architecture

The project includes an AWS EKS deployment architecture and implementation guide covering:

- AWS infrastructure
- IAM and VPC
- Amazon EKS
- Kubernetes deployments and services
- Container registry integration
- Prometheus and Grafana
- Security and troubleshooting

Important: AWS EKS deployment is documented as a planned implementation. It should not be considered an executed cloud deployment until the infrastructure and application are deployed and verified.

## Reliability Engineering Practices

This project documents important SRE practices:

- Monitoring and observability
- Incident response
- Root cause analysis
- Backup and disaster recovery
- Capacity planning
- Service-level indicators
- Service-level objectives
- Error budget management
- Infrastructure troubleshooting

## Project Status

Completed and verified locally:

- Docker application build and execution
- GitLab CI/CD pipeline execution
- Container image push to GitLab Registry
- Local container deployment
- Prometheus and Grafana monitoring setup

Documented for future implementation:

- AWS EKS cloud deployment
- Kubernetes production architecture
- Cloud infrastructure reliability practices

## Repository Links

GitHub Repository:

[https://github.com/nagaks9/sre-gitlab-pipeline](https://github.com/nagaks9/sre-gitlab-pipeline)

GitLab Repository:

[https://gitlab.com/Nagaks/sre-gitlab-pipeline](https://gitlab.com/Nagaks/sre-gitlab-pipeline)

## Conclusion

This project demonstrates practical SRE foundations through Docker containerization, CI/CD automation, monitoring, Linux administration, troubleshooting, and cloud-native architecture documentation.

