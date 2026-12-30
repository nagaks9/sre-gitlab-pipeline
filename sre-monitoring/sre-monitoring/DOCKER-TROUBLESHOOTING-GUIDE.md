# Docker Troubleshooting Guide – SRE Beginner Project

## 1. Introduction

Docker is a containerization platform used to package and run applications in isolated environments.

This guide explains common Docker problems and how to troubleshoot them step by step.

## 2. Check Docker Installation

```bash
docker --version
docker info
docker version
```

Purpose:
- `docker --version`: Docker CLI version.
- `docker info`: Docker engine information.
- `docker version`: Client and server versions.

## 3. Container Lifecycle Troubleshooting

### List running containers

```bash
docker ps
```

### List all containers

```bash
docker ps -a
```

### Start container

```bash
docker start CONTAINER_NAME
```

### Stop container

```bash
docker stop CONTAINER_NAME
```

### Restart container

```bash
docker restart CONTAINER_NAME
```

### Remove container

```bash
docker rm CONTAINER_NAME
```

## 4. Container Not Starting

Check container status:

```bash
docker ps -a
```

Check logs:

```bash
docker logs CONTAINER_NAME
```

Inspect configuration:

```bash
docker inspect CONTAINER_NAME
```

Common causes:
- Incorrect application configuration.
- Missing environment variables.
- Application startup failure.
- Invalid image.
- Port conflict.

## 5. Container Restarting Continuously

Check:

```bash
docker ps -a
docker logs CONTAINER_NAME
docker inspect CONTAINER_NAME
```

Investigate:
- Application process failure.
- Incorrect startup command.
- Health check failures.
- Resource exhaustion.

## 6. Docker Logs Troubleshooting

View logs:

```bash
docker logs CONTAINER_NAME
```

Follow logs:

```bash
docker logs -f CONTAINER_NAME
```

Show last 100 lines:

```bash
docker logs --tail 100 CONTAINER_NAME
```

Show timestamps:

```bash
docker logs -t CONTAINER_NAME
```

## 7. Docker Networking Troubleshooting

List networks:

```bash
docker network ls
```

Inspect network:

```bash
docker network inspect NETWORK_NAME
```

Create network:

```bash
docker network create sre-network
```

Connect container:

```bash
docker network connect sre-network CONTAINER_NAME
```

Check port mapping:

```bash
docker port CONTAINER_NAME
```

Common issues:
- Incorrect port mapping.
- Containers on different networks.
- Application listening on the wrong interface.
- DNS resolution failure.

## 8. Docker Volume Troubleshooting

List volumes:

```bash
docker volume ls
```

Inspect volume:

```bash
docker volume inspect VOLUME_NAME
```

Create volume:

```bash
docker volume create sre-data
```

Check container mounts:

```bash
docker inspect CONTAINER_NAME
```

Common issues:
- Incorrect mount path.
- File permissions.
- Missing volume.
- Data written inside a non-persistent container filesystem.

## 9. CPU and Memory Troubleshooting

Check resource usage:

```bash
docker stats
```

Check one container:

```bash
docker stats CONTAINER_NAME
```

Run with memory limit:

```bash
docker run -d --memory=512m nginx
```

Run with CPU limit:

```bash
docker run -d --cpus=1 nginx
```

Investigate:
- High CPU utilization.
- Memory leaks.
- OOMKilled containers.
- Resource limits that are too low.

## 10. Docker Image Troubleshooting

List images:

```bash
docker images
```

Inspect image:

```bash
docker image inspect IMAGE_NAME
```

Remove image:

```bash
docker rmi IMAGE_NAME
```

Build image:

```bash
docker build -t sre-app .
```

Build without cache:

```bash
docker build --no-cache -t sre-app .
```

Common issues:
- Incorrect Dockerfile.
- Missing build context files.
- Invalid base image.
- Registry authentication failure.
- Insufficient disk space.

## 11. Docker Disk Troubleshooting

Check Docker disk usage:

```bash
docker system df
```

Remove stopped containers:

```bash
docker container prune
```

Remove unused images:

```bash
docker image prune
```

Remove unused networks:

```bash
docker network prune
```

Review unused resources before pruning. Avoid `docker system prune -a --volumes` unless you understand exactly what data and resources it will remove.

## 12. Application Port Troubleshooting

Example:

```bash
docker run -d -p 8080:80 nginx
```

Verify:

```bash
docker ps
docker port CONTAINER_NAME
```

Open:

http://localhost:8080

If the application does not open:
1. Verify container status.
2. Check container logs.
3. Verify host port mapping.
4. Check whether another application is using the port.
5. Confirm application is listening on the expected container port.

## 13. Real-Time Troubleshooting Scenarios

### Scenario 1: Container exited

```bash
docker ps -a
docker logs CONTAINER_NAME
```

Identify the application error and correct the configuration.

### Scenario 2: Website unavailable

```bash
docker ps
docker port CONTAINER_NAME
docker logs CONTAINER_NAME
```

Check container status and port mapping.

### Scenario 3: High CPU

```bash
docker stats
```

Identify the container consuming excessive CPU.

### Scenario 4: Container cannot connect to another container

```bash
docker network ls
docker network inspect NETWORK_NAME
```

Verify both containers share the expected network.

### Scenario 5: Container memory exhaustion

```bash
docker stats
docker inspect CONTAINER_NAME
```

Review memory usage, configured limits and application logs.

## 14. Important Docker Commands

| Command | Purpose |
|---|---|
| `docker ps` | Running containers |
| `docker ps -a` | All containers |
| `docker images` | List images |
| `docker logs` | View logs |
| `docker inspect` | Inspect configuration |
| `docker exec -it` | Enter running container |
| `docker stats` | Resource usage |
| `docker events` | Docker events |
| `docker network ls` | List networks |
| `docker volume ls` | List volumes |
| `docker system df` | Disk usage |
| `docker compose ps` | Compose services |
| `docker compose logs` | Compose logs |

## 15. SRE Troubleshooting Workflow

1. Identify the reported issue.
2. Check container status.
3. Collect application logs.
4. Inspect container configuration.
5. Check CPU and memory.
6. Verify networking and ports.
7. Check storage and filesystem.
8. Identify root cause.
9. Apply a controlled fix.
10. Verify application recovery.
11. Document the incident.

## 16. Interview Questions

1. What is the difference between an image and a container?
2. Why does a container exit?
3. How do you troubleshoot a restart loop?
4. How do you check container logs?
5. What is Docker networking?
6. What is a Docker volume?
7. How do you troubleshoot port conflicts?
8. What is OOMKilled?
9. How do you check container CPU and memory?
10. How do you troubleshoot a failed Docker build?


# Docker Troubleshooting Guide – SRE Beginner Project

## 1. Introduction

Docker is a containerization platform used to package and run applications in isolated environments.

This guide explains common Docker problems and how to troubleshoot them step by step.

## 2. Check Docker Installation

```bash
docker --version
docker info
docker version
```

Purpose:
- `docker --version`: Docker CLI version.
- `docker info`: Docker engine information.
- `docker version`: Client and server versions.

## 3. Container Lifecycle Troubleshooting

### List running containers

```bash
docker ps
```

### List all containers

```bash
docker ps -a
```

### Start container

```bash
docker start CONTAINER_NAME
```

### Stop container

```bash
docker stop CONTAINER_NAME
```

### Restart container

```bash
docker restart CONTAINER_NAME
```

### Remove container

```bash
docker rm CONTAINER_NAME
```

## 4. Container Not Starting

Check container status:

```bash
docker ps -a
```

Check logs:

```bash
docker logs CONTAINER_NAME
```

Inspect configuration:

```bash
docker inspect CONTAINER_NAME
```

Common causes:
- Incorrect application configuration.
- Missing environment variables.
- Application startup failure.
- Invalid image.
- Port conflict.

## 5. Container Restarting Continuously

Check:

```bash
docker ps -a
docker logs CONTAINER_NAME
docker inspect CONTAINER_NAME
```

Investigate:
- Application process failure.
- Incorrect startup command.
- Health check failures.
- Resource exhaustion.

## 6. Docker Logs Troubleshooting

View logs:

```bash
docker logs CONTAINER_NAME
```

Follow logs:

```bash
docker logs -f CONTAINER_NAME
```

Show last 100 lines:

```bash
docker logs --tail 100 CONTAINER_NAME
```

Show timestamps:

```bash
docker logs -t CONTAINER_NAME
```

## 7. Docker Networking Troubleshooting

List networks:

```bash
docker network ls
```

Inspect network:

```bash
docker network inspect NETWORK_NAME
```

Create network:

```bash
docker network create sre-network
```

Connect container:

```bash
docker network connect sre-network CONTAINER_NAME
```

Check port mapping:

```bash
docker port CONTAINER_NAME
```

Common issues:
- Incorrect port mapping.
- Containers on different networks.
- Application listening on the wrong interface.
- DNS resolution failure.

## 8. Docker Volume Troubleshooting

List volumes:

```bash
docker volume ls
```

Inspect volume:

```bash
docker volume inspect VOLUME_NAME
```

Create volume:

```bash
docker volume create sre-data
```

Check container mounts:

```bash
docker inspect CONTAINER_NAME
```

Common issues:
- Incorrect mount path.
- File permissions.
- Missing volume.
- Data written inside a non-persistent container filesystem.

## 9. CPU and Memory Troubleshooting

Check resource usage:

```bash
docker stats
```

Check one container:

```bash
docker stats CONTAINER_NAME
```

Run with memory limit:

```bash
docker run -d --memory=512m nginx
```

Run with CPU limit:

```bash
docker run -d --cpus=1 nginx
```

Investigate:
- High CPU utilization.
- Memory leaks.
- OOMKilled containers.
- Resource limits that are too low.

## 10. Docker Image Troubleshooting

List images:

```bash
docker images
```

Inspect image:

```bash
docker image inspect IMAGE_NAME
```

Remove image:

```bash
docker rmi IMAGE_NAME
```

Build image:

```bash
docker build -t sre-app .
```

Build without cache:

```bash
docker build --no-cache -t sre-app .
```

Common issues:
- Incorrect Dockerfile.
- Missing build context files.
- Invalid base image.
- Registry authentication failure.
- Insufficient disk space.

## 11. Docker Disk Troubleshooting

Check Docker disk usage:

```bash
docker system df
```

Remove stopped containers:

```bash
docker container prune
```

Remove unused images:

```bash
docker image prune
```

Remove unused networks:

```bash
docker network prune
```

Review unused resources before pruning. Avoid `docker system prune -a --volumes` unless you understand exactly what data and resources it will remove.

## 12. Application Port Troubleshooting

Example:

```bash
docker run -d -p 8080:80 nginx
```

Verify:

```bash
docker ps
docker port CONTAINER_NAME
```

Open:

http://localhost:8080

If the application does not open:
1. Verify container status.
2. Check container logs.
3. Verify host port mapping.
4. Check whether another application is using the port.
5. Confirm application is listening on the expected container port.

## 13. Real-Time Troubleshooting Scenarios

### Scenario 1: Container exited

```bash
docker ps -a
docker logs CONTAINER_NAME
```

Identify the application error and correct the configuration.

### Scenario 2: Website unavailable

```bash
docker ps
docker port CONTAINER_NAME
docker logs CONTAINER_NAME
```

Check container status and port mapping.

### Scenario 3: High CPU

```bash
docker stats
```

Identify the container consuming excessive CPU.

### Scenario 4: Container cannot connect to another container

```bash
docker network ls
docker network inspect NETWORK_NAME
```

Verify both containers share the expected network.

### Scenario 5: Container memory exhaustion

```bash
docker stats
docker inspect CONTAINER_NAME
```

Review memory usage, configured limits and application logs.

## 14. Important Docker Commands

| Command | Purpose |
|---|---|
| `docker ps` | Running containers |
| `docker ps -a` | All containers |
| `docker images` | List images |
| `docker logs` | View logs |
| `docker inspect` | Inspect configuration |
| `docker exec -it` | Enter running container |
| `docker stats` | Resource usage |
| `docker events` | Docker events |
| `docker network ls` | List networks |
| `docker volume ls` | List volumes |
| `docker system df` | Disk usage |
| `docker compose ps` | Compose services |
| `docker compose logs` | Compose logs |

## 15. SRE Troubleshooting Workflow

1. Identify the reported issue.
2. Check container status.
3. Collect application logs.
4. Inspect container configuration.
5. Check CPU and memory.
6. Verify networking and ports.
7. Check storage and filesystem.
8. Identify root cause.
9. Apply a controlled fix.
10. Verify application recovery.
11. Document the incident.



## 16. Project Completion Checklist

- [ ] Docker installation verified.
- [ ] Container lifecycle commands practiced.
- [ ] Container logs inspected.
- [ ] Networking troubleshot.
- [ ] Volumes inspected.
- [ ] CPU and memory monitored.
- [ ] Image build failures understood.
- [ ] Disk cleanup reviewed.
- [ ] Troubleshooting scenarios practiced.
- [ ] Documentation uploaded to GitHub.

**Note:** Practice destructive commands only on test containers and test data. This guide is for a local Docker lab, not a production server.


- [ ] Documentation uploaded to GitHub.

**Note:** Practice destructive commands only on test containers and test data. This guide is for a local Docker lab, not a production server.
