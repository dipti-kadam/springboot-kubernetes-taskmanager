# Spring Boot Task Manager Kubernetes Project

## Project Overview
This project demonstrates deploying a Spring Boot Task Manager REST API with PostgreSQL database on Kubernetes using Minikube on AWS EC2.

## Technologies Used
- Java 21
- Spring Boot
- Spring Data JPA
- PostgreSQL 16
- Docker
- Docker Hub
- Kubernetes
- Minikube
- AWS EC2
- kubectl

## Architecture
- Spring Boot application runs on port 8082.
- PostgreSQL database runs on port 5432.
- Kubernetes Services provide internal communication.
- PersistentVolumeClaim provides database storage.
- Kubernetes Secret stores database credentials.
- NodePort exposes the Task Manager application within the cluster.

## Kubernetes Resources
- Namespace: taskmanager
- Deployment: taskmanager-app
- Deployment: postgres
- Service: taskmanager-service
- Service: postgres-service
- PersistentVolumeClaim: postgres-pvc
- Secret: postgres-secret

## Docker Image
Docker Hub: diptikadamdocker/taskmanager-app

Version: v2

## Application API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/tasks | Get all tasks |
| GET | /api/tasks/{id} | Get task by ID |
| POST | /api/tasks | Create a task |
| PUT | /api/tasks/{id} | Update a task |
| DELETE | /api/tasks/{id} | Delete a task |
| GET | /actuator/health | Check application health |

## Deployment Steps

1. Start Minikube.
2. Create the taskmanager namespace.
3. Configure PostgreSQL credentials using Kubernetes Secret.
4. Deploy PostgreSQL with PersistentVolumeClaim.
5. Create PostgreSQL Service.
6. Deploy the Spring Boot application.
7. Create the Task Manager NodePort Service.
8. Verify application health and API endpoints.

## Scaling and Rolling Updates

- Scaled the Spring Boot deployment from 1 to 2 replicas.
- Updated the Docker image from v1 to v2.
- Verified the Kubernetes rolling update.

## Monitoring

Installed Metrics Server and checked node and pod resource usage using:

```bash
kubectl top nodes
kubectl top pods -n taskmanager
