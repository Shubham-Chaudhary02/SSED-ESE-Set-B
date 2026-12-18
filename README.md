# SSED ESE Set B - Food Ordering Application

## Project Overview
Containerized food ordering application deployed on Kubernetes with monitoring and alerting using Prometheus and Grafana.

## Technology Stack
- Angular Frontend
- Java Spring Boot Backend
- MySQL Database
- Docker
- Kubernetes
- Prometheus
- Grafana

## Docker Images
- shubhamchaudhary02/food-frontend:v1
- shubhamchaudhary02/food-backend:v1

## Deployment Commands

kubectl config use-context docker-desktop
kubectl apply -f k8s/
kubectl get all -n food-ordering
kubectl get pvc -n food-ordering

## Application URLs
- Frontend: http://localhost:30080
- Menu API: http://localhost:30080/api/menu
- Health: http://localhost:30080/actuator/health
- Metrics: http://localhost:30080/actuator/prometheus
- Grafana: http://localhost:30300

## Kubernetes Configuration
- Namespace: food-ordering
- ConfigMap and Secret
- Persistent Volume Claim for MySQL
- Deployments and Services
- Resource requests and limits
- Backend health probes
- Frontend NodePort service

## Grafana Dashboard
Food Ordering Application Performance

Panels:
- Request Rate
- P95 Latency
- 5xx Error Rate
- Backend Availability

## Alert Configuration
- Alert: High P95 Latency
- Threshold: Above 1 second
- Pending period: 2 minutes
- Evaluation interval: 1 minute
- Minimum traffic: 0.1 requests per second

A controlled alert test was performed by temporarily reducing the threshold to 0.001 seconds. Pending and Firing states were observed. The original threshold must be restored to 1 second.

## Limitations
- kube-state-metrics is unavailable. Prometheus scrape availability is used instead of Kubernetes pod readiness.
- The 5xx panel uses a zero fallback when the error series is absent.
- Application URLs are accessible locally through Docker Desktop Kubernetes.
- Database credentials are for local demonstration only.

## Evidence
Deployment and monitoring screenshots are available in the screenshots directory.
Grafana exports are available in the grafana directory if successfully exported.

## Prometheus URL
http://localhost:30090
