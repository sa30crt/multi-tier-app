Name: Sanaa Ali Rani 
Student ID: 2107934 
Module: Cloud Technologies  
GitHub: https://github.com/sa30crt/multi-tier-app.git  

# ACMEInnovateNow Multi-Tier To-Do Application

This repository is my submission for the ACMEInnovateNow Cloud Technologies project.

I took a simple three-tier to-do application using React, Node/Express, and PostgreSQL, and deployed it using Docker, Kubernetes, security controls, monitoring, serverless OpenFaaS, and a small edge computing setup with K3s.

The technical logbook, written report, and demonstration video are submitted separately as part of my final portfolio. This repository contains the application code, infrastructure-as-code files, and deployment instructions.

---

## Clone the repository

```bash
git clone https://github.com/sa30crt/multi-tier-app.git
cd multi-tier-app
```

---

## Infrastructure as Code included in this repository

| Component | Files |
|---|---|
| Container images | `backend/Dockerfile`, `web/Dockerfile`, `.dockerignore` |
| Local orchestration | `docker-compose.yml` |
| Database schema | `db/init.sql` |
| Kubernetes workloads | `k8s/backend-deployment.yaml`, `k8s/backend-service.yaml`, `k8s/frontend-deployment.yaml`, `k8s/frontend-service.yaml`, `k8s/db-deployment.yaml`, `k8s/db-service.yaml` |
| Kubernetes configuration | `k8s/db-configmap.yaml`, `k8s/db-secret.yaml` |
| Persistent storage | `k8s/db-pvc.yaml`, `k8s/postgres-pvc.yaml` |
| Security | `Policies/`, `Rbac/` |
| Monitoring | `k8s/monitoring/` |
| Serverless | `serverless/openfaas/` |
| Edge simulation | `edge/` |

---

## What the application does

- View, add, edit, and delete tasks in a web interface
- Store data in PostgreSQL
- Use a REST API for communication between frontend and backend
- Run locally using Docker Compose
- Run in Kubernetes using Minikube
- Apply security controls using Network Policies and RBAC
- Expose monitoring data using Prometheus and Grafana
- Demonstrate serverless functionality using OpenFaaS
- Simulate edge deployment using K3s/k3d

---

## Project structure

| Folder / file | Purpose |
|---|---|
| `backend/` | Node.js and Express backend API |
| `web/` | React frontend application |
| `db/` | PostgreSQL database schema and setup file |
| `docker-compose.yml` | Runs frontend, backend, and database together locally |
| `k8s/` | Kubernetes manifests for deployments, services, config, secrets, and storage |
| `Policies/` | Kubernetes Network Policy files |
| `Rbac/` | Role-Based Access Control files |
| `k8s/monitoring/` | Prometheus and Grafana configuration |
| `serverless/openfaas/` | OpenFaaS serverless function |
| `edge/` | K3s/k3d edge computing simulation |

---

## Requirements

- Windows 10/11 or similar operating system
- Docker Desktop
- Node.js 18 or above
- Minikube
- kubectl
- k3d
- PowerShell
- Optional: faas-cli, Helm, or arkade for OpenFaaS

Check Docker is running:

```bash
docker version
```

You should see both Client and Server information. If not, start Docker Desktop first.

---

# 1. Docker Compose deployment

This was the first way I ran the full application in containers.

```bash
git clone https://github.com/sa30crt/multi-tier-app.git
cd multi-tier-app
docker compose up --build
```

Wait until the database, backend, and frontend containers are running.

| Service | URL |
|---|---|
| Website | http://localhost:3000 |
| API | http://localhost:5000/api/todos |
| Health check | http://localhost:5000/health |
| Metrics | http://localhost:5000/metrics |

Stop the containers:

```bash
docker compose down
```

Note: If port `5000` is already in use, change the backend port mapping in `docker-compose.yml`, for example:

```yaml
ports:
  - "5001:5000"
```

Then update the frontend API URL to use port `5001`.

---

# 2. Run without Docker

This is optional, but it is useful for understanding how each part of the application works before containerising it.

## Database

Install PostgreSQL and create the database:

```bash
psql -U postgres -d todo -f db/init.sql
```

## Backend

```bash
cd backend
npm install
npm start
```

## Frontend

Open a second terminal:

```bash
cd web
npm install
npm start
```

---

# 3. Kubernetes on Minikube

I converted the Docker Compose setup into Kubernetes manifest files.

Start Minikube with Calico so that Network Policies work correctly:

```bash
minikube start --driver=docker --cpus=4 --memory=6144 --cni=calico
```

Apply the Kubernetes files:

```bash
kubectl apply -f k8s/
```

Check the pods:

```bash
kubectl get pods
```

Check the services:

```bash
kubectl get svc
```

Get the frontend URL:

```bash
minikube service frontend --url
```

---

# 4. Security

Security controls were added to make the application more suitable for a cloud-native environment.

## Network Policies

Network Policies are used to control traffic between the application tiers.

The intended traffic flow is:

```text
Frontend  →  Backend  →  PostgreSQL
```

The frontend should not connect directly to the database.

Network Policy files are stored in:

```text
Policies/
```

Apply them with:

```bash
kubectl apply -f Policies/
```

## RBAC

RBAC is used to apply the principle of least privilege.

The RBAC files are stored in:

```text
Rbac/
```

Apply them with:

```bash
kubectl apply -f Rbac/
```

This helps ensure that service accounts only have the permissions they need.

---

# 5. Monitoring with Prometheus and Grafana

A monitoring stack was added using Prometheus and Grafana.

Prometheus is used to collect metrics, and Grafana is used to display dashboards.

Monitoring files are stored in:

```text
k8s/monitoring/
```

Deploy monitoring:

```bash
kubectl apply -f k8s/monitoring/
```

Access Grafana locally:

```bash
kubectl port-forward svc/grafana 3001:3000
```

Open:

```text
http://localhost:3001
```

Default login:

```text
Username: admin
Password: admin
```

---

# 6. OpenFaaS serverless function

OpenFaaS was added to demonstrate serverless computing.

The function is stored in:

```text
serverless/openfaas/
```

The function is a small `todo-notify` function used to demonstrate lightweight event-driven processing.

Install OpenFaaS:

```powershell
.\serverless\openfaas\install-openfaas.ps1
```

Port forward the OpenFaaS gateway:

```bash
kubectl port-forward -n openfaas svc/gateway 8080:8080
```

Open:

```text
http://localhost:8080
```

---

# 7. Edge computing with K3s/k3d

A lightweight edge computing setup was added using K3s through k3d.

The edge setup is stored in:

```text
edge/
```

Run the edge setup:

```powershell
.\edge\setup-edge.ps1
```

Open the edge service:

```text
http://localhost:8088
```

The edge part demonstrates how a smaller Kubernetes environment can be used to run lightweight services close to users or devices.



# Problems I ran into and fixes

| Issue | Fix |
|---|---|
| Docker was not connecting | Started Docker Desktop |
| Port 5000 was already in use | Changed backend mapping to `5001:5000` |
| Database connection failed | Checked database username, password, and environment variables |
| Kubernetes pods were not starting | Checked pod logs with `kubectl logs` |
| ImagePullBackOff in Kubernetes | Rebuilt images and checked image names |
| Network Policies not working | Started Minikube with Calico |
| Grafana not opening | Used `kubectl port-forward` |
| OpenFaaS gateway not loading | Checked the `openfaas` namespace and gateway service |
| Edge service not loading | Checked k3d cluster and port mapping |



# What I learned

During this project, I learned:

- How to containerise frontend and backend services using Docker
- How Docker Compose connects multiple services together
- How to move from Docker Compose to Kubernetes manifests
- How Kubernetes Deployments and Services work
- How ConfigMaps and Secrets separate configuration from code
- How Persistent Volume Claims keep database data after pod restarts
- Why Network Policies are important for isolating application tiers
- How RBAC supports least privilege access
- How Prometheus and Grafana support monitoring and observability
- How OpenFaaS can be used for small serverless functions
- How K3s/k3d can simulate an edge computing environment

