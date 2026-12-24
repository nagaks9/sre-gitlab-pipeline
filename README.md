# sre-gitlab-pipeline
# SRE GitLab CI/CD Docker Project

## Project Overview
This project demonstrates Docker containerization and GitLab CI/CD automation.

## Technologies Used
- Docker
- GitLab CI/CD
- GitLab Container Registry
- Nginx
- GitHub

## Project Features
- Created Docker image using Dockerfile.
- Containerized a web application using Nginx.
- Configured GitLab CI/CD pipeline.
- Automated Docker image build and push.
- Stored images in GitLab Container Registry.
- Pulled and deployed the container locally.

## Run Locally

```bash
docker build -t sre-docker-app .
docker run -d -p 8080:80 --name sre-container sre-docker-app
```

Open http://localhost:8080 in your browser.

## GitLab Project
https://gitlab.com/Nagaks/sre-gitlab-pipeline
