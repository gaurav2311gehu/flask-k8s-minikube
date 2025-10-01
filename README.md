# Flask Multi-Container App with Kubernetes

This repository contains a **multi-container Flask application** deployed on **Minikube** with Kubernetes.  
The project demonstrates a realistic setup with a backend API, frontend Nginx proxy, a sidecar logger, and an Ingress for exposing the app locally.

---

## Architecture

Frontend Pod
├─ nginx (serves frontend + proxies to backend)
└─ sidecar-logger (tails nginx logs)

Backend Pod
└─ Python Flask app (backend-service:5000)

Kubernetes Resources
├─ Deployments
├─ Services (ClusterIP)
└─ Ingress (myapp.local → frontend-service)


---

## Features

- **Python Flask backend** serving API
- **Nginx frontend** with reverse proxy
- **Sidecar container** logging frontend requests
- **Kubernetes Deployment & Service**
- **Ingress** to expose frontend via `myapp.local`
- Fully containerized with Docker

---

## Prerequisites

- Docker Desktop (or Docker engine)
- WSL2 (for Windows) or Linux
- Minikube
- kubectl
- Python 3.11+ (for local Flask testing)

---

## Project Structure

flask-app/
│
├─ app.py # Flask backend app
├─ requirements.txt # Python dependencies
├─ Dockerfile # Flask backend image
├─ templates/ # HTML templates
├─ K8s/
│ ├─ backend_deployment.yaml
│ ├─ frontend-deployment.yaml
│ ├─ nginx-config.yaml
│ └─ ingress.yaml


---

## Setup & Run Locally

1. **Build Docker image for backend**
```bash
docker build -t your-dockerhub-username/flask_backend:v1 .
docker push your-dockerhub-username/flask_backend:v1

Start Minikube
minikube start --driver=docker

Enable Ingress
minikube addons enable ingress
minikube tunnel

Deploy Kubernetes resources
kubectl apply -f K8s/backend_deployment.yaml
kubectl apply -f K8s/frontend-deployment.yaml
kubectl apply -f K8s/ingress.yaml
kubectl apply -f K8s/nginx-config.yaml


Author
Gaurav Saini – Cloud & DevOps Engineer