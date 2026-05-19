# Kubernetes Deployment on AWS EKS

Deployed a multi-container application on AWS EKS using Kubernetes manifests with Auto Scaling and Ingress configuration.

## Tools & Technologies
- Kubernetes (EKS)
- AWS EKS
- Docker
- Nginx Ingress Controller

## How It Works
1. App is containerized using Docker
2. Kubernetes manifests are applied to EKS cluster
3. LoadBalancer service exposes the app externally
4. HPA automatically scales pods based on CPU usage
5. Ingress controller manages external traffic routing

## Project Structure
├── deployment.yaml
├── service.yaml
├── hpa.yaml
├── ingress.yaml
└── README.md

## Key Concepts Demonstrated
- Kubernetes Deployments and Services
- Horizontal Pod Autoscaling (HPA)
- Ingress controller configuration
- Resource requests and limits
- AWS EKS cluster deployment
