# Kubernetes & Nginx Deployment – Telemedicine Platform

## 1. Overview

This directory contains the Kubernetes deployment configuration for the Scalable Telemedicine Platform.

The application is deployed inside a Kubernetes cluster using Deployments, Services, ConfigMaps, Secrets, Persistent Volumes, Jobs, and Nginx Ingress.

## 2. Architecture

The deployment consists of the following components:

- **Telemedicine Application:** Runs as a Kubernetes Deployment with 2 replicas.
- **PostgreSQL:** Database Deployment with persistent storage.
- **Services:** Provide internal communication between application components.
- **ConfigMap:** Stores non-sensitive application configuration.
- **Secret:** Stores sensitive environment variables.
- **Migrator Job:** Executes database migrations.
- **Nginx Ingress Controller:** Routes external HTTP traffic to the application.

### Request Flow

Browser → Nginx Ingress Controller → Telemedicine Application Service → Application Pods

The application communicates with PostgreSQL through its internal Kubernetes Service.

## 3. Kubernetes Resources
| Resource | Name | Manifest |
|---|---|---|
| Namespace | telemedicine | namespace.yaml |
| Application Deployment | telemedicine-app | app-deployment.yaml |
| Application Service | telemedicine-app | app-service.yaml |
| PostgreSQL Deployment | postgres | postgres/deployment.yaml |
| PostgreSQL Service | postgres | postgres/service.yaml |
| PersistentVolumeClaim | postgres-pvc | postgres/pvc.yaml |
| ConfigMap | telemedicine-config | configmap.yaml |
| Secret | telemedicine-secrets | Created separately |
| Migration Job | telemedicine-migrator | migrator-job.yaml |
| Ingress | telemedicine-ingress | ingress.yaml |

## 4. Application Scaling

The application Deployment is configured to run two replicas.

```bash
kubectl scale deployment telemedicine-app --replicas=2 -n telemedicine
```

Check Deployment status:

```bash
kubectl get deployments -n telemedicine
```

Check application Pods:

```bash
kubectl get pods -n telemedicine -l app=telemedicine-app
```

## 5. Nginx Ingress Configuration

The application is exposed through an Nginx Ingress resource.

- **Ingress Class:** nginx
- **Host:** telemedicine.local
- **Path:** /
- **Backend Service:** telemedicine-app
- **Backend Port:** 3000

Ingress status:

```bash
kubectl get ingress -n telemedicine
```

Inspect Ingress configuration:

```bash
kubectl describe ingress telemedicine-ingress -n telemedicine
```

## 6. Health Checks

The application exposes a health endpoint:

```text
/api/health
```

Kubernetes uses:

- **Readiness Probe:** Checks whether the application is ready to receive traffic.
- **Liveness Probe:** Checks whether the application is healthy.

Test the endpoint through Ingress:

```bash
curl -i http://telemedicine.local/api/health
```

Expected response:

```json
{"ok":true}
```

## 7. Self-Healing Verification

Kubernetes Deployment automatically recreates failed or deleted Pods to maintain the desired replica count.

A Pod deletion test was performed:

```bash
kubectl delete pod <pod-name> -n telemedicine
```

The Deployment created a replacement Pod automatically.

## 8. Load Distribution Verification

The application was scaled to two replicas, and the Ingress health endpoint was tested repeatedly.

Requests were successfully routed to different application Pod IP addresses.

## 9. Kustomize Deployment

The Kubernetes resources are organized using Kustomize.

Preview the generated resources:

```bash
kubectl kustomize k8s
```

Apply the configuration:

```bash
kubectl apply -k k8s
```

## 10. Useful Commands

```bash
kubectl get all -n telemedicine
kubectl get ingress -n telemedicine
kubectl get pvc -n telemedicine
kubectl get jobs -n telemedicine
kubectl describe deployment telemedicine-app -n telemedicine
```

## 11. Security Notes

- Sensitive configuration is stored in Kubernetes Secrets.
- Database credentials are not stored in ConfigMaps.
- The application and database communicate through internal Kubernetes Services.
- Secrets and credentials must not be committed to GitHub.

## 12. Conclusion

The Telemedicine Platform was deployed successfully on Kubernetes with two application replicas, PostgreSQL persistent storage, internal service communication, and Nginx Ingress routing.

Health checks, application scaling, Pod recovery, and HTTP routing were tested successfully.
