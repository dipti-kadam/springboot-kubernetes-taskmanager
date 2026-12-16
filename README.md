
# Spring Boot Task Manager Kubernetes Project

## 1. Project Overview
This project demonstrates deploying a Spring Boot Task Manager REST API with PostgreSQL on Kubernetes using Minikube hosted on AWS EC2.

## 2. Technologies Used
- Java 21
- Spring Boot
- Spring Data JPA
- PostgreSQL 16
- Maven
- Docker
- Docker Hub
- Kubernetes
- Minikube
- AWS EC2
- kubectl
- Metrics Server
- Kubernetes Dashboard

## 3. Project Architecture
- Spring Boot application runs on port 8082.
- PostgreSQL database runs on port 5432.
- Kubernetes Services provide internal communication.
- PersistentVolumeClaim provides database storage.
- Kubernetes Secret stores database credentials.
- NodePort exposes the Task Manager application within the cluster.
- Application runs with two replicas.

## 4. Docker Image
Docker Hub: https://hub.docker.com/r/diptikadamdocker/taskmanager-app

Image versions:
- v1
- v2

## 5. Kubernetes Resources
- Namespace: taskmanager
- Deployment: taskmanager-app
- Deployment: postgres
- Service: taskmanager-service
- Service: postgres-service
- PersistentVolumeClaim: postgres-pvc (2Gi)
- Secret: postgres-secret

## 6. Application API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/tasks | Get all tasks |
| GET | /api/tasks/{id} | Get task by ID |
| POST | /api/tasks | Create a task |
| PUT | /api/tasks/{id} | Update a task |
| DELETE | /api/tasks/{id} | Delete a task |
| GET | /actuator/health | Health check |

## 7. Deployment and Testing
1. Started Minikube on AWS EC2 using Docker driver.
2. Created the taskmanager namespace.
3. Created Kubernetes Secret for PostgreSQL credentials.
4. Created a 2Gi PersistentVolumeClaim.
5. Deployed PostgreSQL and its Service.
6. Deployed the Spring Boot application.
7. Created the Task Manager NodePort Service.
8. Verified application health.
9. Tested GET, POST, PUT and DELETE API operations.

## 8. Persistent Storage Verification
- Created a test task through the REST API.
- Deleted the PostgreSQL pod.
- Kubernetes recreated the PostgreSQL pod.
- Verified that the previously saved task was still available.
- Confirmed that the PersistentVolumeClaim remained Bound.

## 9. Scaling and Rolling Updates
- Scaled the application from one to two replicas.
- Built and pushed Docker image v2.
- Updated the Kubernetes Deployment from v1 to v2.
- Verified successful rollout using kubectl rollout status.

## 10. Monitoring
Installed Metrics Server and checked node and pod resource usage.

Commands:
```bash
kubectl top nodes
kubectl top pods -n taskmanager
```

## 11. Kubernetes Dashboard
- Enabled the Minikube Dashboard addon.
- Verified Dashboard and metrics-scraper pods.
- Accessed Dashboard through an SSH tunnel.
- Selected the taskmanager namespace.
- Verified application Deployments and Pods.

## 12. Recovery Verification
After restarting the EC2 instance:
- Started the existing Minikube cluster.
- Verified that the Kubernetes node was Ready.
- Verified application and PostgreSQL pods were Running.
- Checked application health.
- Confirmed previously saved PostgreSQL data was available.

## 13. Conclusion
The project demonstrates containerizing and deploying a Spring Boot application with PostgreSQL on Kubernetes. It covers Deployments, Services, Secrets, PersistentVolumes, scaling, rolling updates, monitoring, Dashboard access and recovery verification.

**Note:** The example Secret YAML contains placeholder credentials. Actual credentials are stored in Kubernetes Secret.
