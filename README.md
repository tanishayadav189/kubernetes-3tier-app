# Kubernetes 3-Tier Application

## Project Overview
This project demonstrates a 3-tier architecture deployed on Kubernetes:
- Frontend (Nginx)
- Backend (API)
- Database (MySQL)

##  Architecture
Frontend → Backend → MySQL

## Kubernetes Components Used
- Deployment (for scaling & management)
- Service (ClusterIP & NodePort)
- Pods (application containers)

##  How to Run

1. Start Minikube:
   minikube start

2. Apply all configs:
   kubectl apply -f .

3. Check resources:
   kubectl get pods
   kubectl get svc

4. Access application:
   minikube service frontend

##  Features
- Scalable frontend (multiple replicas)
- Internal communication using services
- Modular architecture

##  Learning Outcome
- Hands-on Kubernetes deployment
- Service networking
- Multi-tier architecture understanding
## Screenshot
<img width="1323" height="437" alt="image" src="https://github.com/user-attachments/assets/fe308b0c-f0b3-4e15-a27a-a7543bc1a7e0" />
