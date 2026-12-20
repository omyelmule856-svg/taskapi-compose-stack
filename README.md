# Task Management API – CI/CD and Kubernetes Deployment

A containerized FastAPI task-management API backed by PostgreSQL and Redis. This repository demonstrates Docker Compose, a Jenkins CI pipeline, Amazon ECR image publishing, and Kubernetes deployment with Helm-managed Traefik Ingress.

## Technology Stack

- **Application:** Python, FastAPI
- **Data services:** PostgreSQL 16, Redis 7
- **Containers:** Docker, Docker Compose
- **CI and image registry:** Jenkins, GitHub Webhooks, Amazon ECR
- **Orchestration:** Kubernetes (Minikube for this lab), Helm
- **Ingress:** Traefik

## Architecture

1. Source code is maintained in GitHub.
2. A GitHub webhook triggers the Jenkins pipeline.
3. Jenkins checks out the code, builds the backend Docker image, logs in to Amazon ECR, and pushes the build-number and `latest` tags.
4. Kubernetes runs the backend, PostgreSQL, and Redis as separate workloads in the `taskapi` namespace.
5. PostgreSQL uses a StatefulSet and PersistentVolumeClaim. Redis and the backend use Deployments.
6. ConfigMap and Secret resources provide runtime configuration and database credentials. Kubernetes Services provide network access between workloads.
7. Traefik is installed with Helm and routes requests for `taskapi.local` to the backend Service.

**CI/CD scope:** Jenkins automates image build and push to ECR. Applying Kubernetes manifests and updating the Kubernetes workload were performed manually with `kubectl`; this repository does not claim an automated Jenkins-to-Kubernetes deployment stage.

## Repository Structure

```text
.
├── k8s/
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secret.example.yaml
│   ├── postgres.yml
│   ├── redis.yml
│   ├── backend.yml
│   └── ingress.yml
├── Dockerfile
├── Jenkinsfile
├── docker-compose.yml
├── app.py
├── models.py
├── requirements.txt
└── README.md
```

## Run with Docker Compose

Prerequisite: Docker with the Compose plugin.

```bash
cp .env.example .env
docker compose up --build -d
```

Open the API documentation at `http://localhost:8000/docs`.

Stop the stack while preserving database data:

```bash
docker compose down
```

Remove containers and the Compose-managed volumes:

```bash
docker compose down -v
```

## Kubernetes Lab Deployment

The Kubernetes manifests in `k8s/` reflect the Minikube lab deployment. The example uses the AWS ECR image URI from the lab; update it if you publish to a different account, region, or repository.

### 1. Start Minikube and create the namespace

```bash
minikube start --driver=docker --cpus=2 --memory=4096
kubectl apply -f k8s/namespace.yaml
```

### 2. Create the application Secret

Do not apply `secret.example.yaml` as-is. Create a local `k8s/secret.yml` with your lab credentials, using the keys shown in `secret.example.yaml`, then apply it:

```bash
kubectl apply -f k8s/secret.yml
```

Keep `secret.yml` out of Git. Kubernetes Secret values are not automatically encrypted just because they are stored as a Secret; use appropriate cluster encryption and RBAC for production.

### 3. Create the ECR image-pull Secret

Authenticate to the AWS account that owns the ECR repository, then create the pull Secret in the same namespace as the backend:

```bash
kubectl create secret docker-registry ecr-registry   --docker-server=867133439550.dkr.ecr.ap-southeast-2.amazonaws.com   --docker-username=AWS   --docker-password="$(aws ecr get-login-password --region ap-southeast-2)"   -n taskapi
```

ECR authorization tokens are temporary and need refreshing when they expire.

### 4. Apply the workloads and networking resources

```bash
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/postgres.yml
kubectl apply -f k8s/redis.yml
kubectl apply -f k8s/backend.yml
kubectl apply -f k8s/ingress.yml
```

Install Traefik using Helm (if it is not already installed):

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik   --namespace traefik   --create-namespace   --set service.spec.type=NodePort   --set ports.web.nodePort=30081   --set ports.websecure.nodePort=30443
```

### 5. Verify the deployment

```bash
kubectl get pods -n taskapi
kubectl get services -n taskapi
kubectl get ingress -n taskapi
```

Test the Ingress route from the Minikube host:

```bash
curl -H "Host: taskapi.local" http://$(minikube ip):30081/health
```

The lab exposed the Minikube NodePort through a host-level `socat` TCP forwarder and used a local hosts-file entry for `taskapi.local`. This is a learning-lab access method, not a production ingress architecture. HTTPS/TLS was not configured in this lab.

## API Endpoints

- `GET /` – API information
- `GET /health` – health check
- `GET /tasks` – list tasks
- `GET /docs` – interactive Swagger documentation

Refer to the application source for the complete endpoint set.

## Security Notes

- Never commit `.env`, `k8s/secret.yml`, AWS credentials, or ECR authorization tokens.
- `secret.example.yaml` is a placeholder template only.
- Restrict IAM permissions and Kubernetes RBAC appropriately.
- For production, use a managed Kubernetes platform, managed secret integration, TLS, and a production-grade ingress/load-balancing setup.
