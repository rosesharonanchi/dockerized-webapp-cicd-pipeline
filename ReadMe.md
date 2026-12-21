
# Dockerized Web Application – End-to-End CI/CD Pipeline with Kubernetes

![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Web_Server-009639?logo=nginx&logoColor=white)
![Render](https://img.shields.io/badge/Render-Cloud_Deployment-purple?logo=render)
![UptimeRobot](https://img.shields.io/badge/UptimeRobot-Monitoring-green)

## Overview

This project demonstrates an end-to-end DevOps implementation for building, containerizing, deploying, and monitoring a web application.

It integrates GitHub, Docker, Docker Hub, GitHub Actions, Render, and UptimeRobot to automate application delivery from source code changes to cloud deployment and availability monitoring.

## Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    v
Docker Image Build
    |
    v
Docker Hub Registry
    |
    v
Render Deployment
    |
    v
Live Web Application
    |
    v
UptimeRobot Monitoring
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Git and GitHub | Version control and source management |
| Docker | Application containerization |
| Docker Hub | Container image registry |
| GitHub Actions | CI/CD automation |
| Nginx Alpine | Web server |
| Render | Cloud deployment |
| UptimeRobot | Application monitoring |
| HTML, CSS, JavaScript | Frontend development |

## Repository Structure

```text
dockerized-webapp-cicd-pipeline/
│
├── .github/
│   └── workflows/
│       └── docker-build.yml
├── css/
├── img/
├── js/
├── Dockerfile
├── index.html
├── README.md
└── Docs.md
```

## Key Features

- Git branching and pull request workflow.
- Docker-based application containerization.
- Automated Docker image builds using GitHub Actions.
- Automated image publishing to Docker Hub.
- Image versioning using `latest` and commit SHA tags.
- Automated Render deployment using a deploy hook.
- UptimeRobot availability monitoring.
- Email notifications for downtime and service recovery.

## Getting Started

### Prerequisites

- [Git](https://git-scm.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- GitHub account
- Docker Hub account

### Clone the Repository

```bash
git clone https://github.com/rosesharonanchi/dockerized-webapp-cicd-pipeline.git
cd dockerized-webapp-cicd-pipeline
```

### Build the Docker Image

```bash
docker build -t dockerized-webapp-cicd-pipeline:latest .
```

### Run the Application

```bash
docker run -d -p 8080:80 --name webapp-container dockerized-webapp-cicd-pipeline:latest
```

Access the application at `http://localhost:8080`.

## Docker Configuration

The application uses Nginx Alpine to serve the website.

```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
```

## CI/CD Pipeline

The GitHub Actions workflow is located at:

`.github/workflows/docker-build.yml`

The pipeline:

1. Checks out the repository.
2. Configures Docker Buildx.
3. Authenticates with Docker Hub using GitHub repository secrets.
4. Builds the Docker image.
5. Publishes the image to Docker Hub on pushes to `main`.
6. Triggers Render deployment after successful image publishing.

Pull requests targeting `main` build the image for validation without publishing it.

### Docker Image

```text
rosesharon/dockerized-webapp-cicd-pipeline:latest
```

### GitHub Actions Secrets

Configure these under **GitHub Repository → Settings → Secrets and variables → Actions**.

| Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |
| `RENDER_DEPLOY_HOOK` | Render deployment hook |

## Deployment and Monitoring

The application is deployed on Render using the Docker image published to Docker Hub.

**Live Application:** [View Deployed Website](https://dockerized-webapp-cicd-pipeline.onrender.com)

UptimeRobot monitors the public application endpoint and provides availability checks, downtime detection, and email notifications.

## Project Resources

| Resource | Link |
|---|---|
| GitHub Repository | [Source Code](https://github.com/rosesharonanchi/dockerized-webapp-cicd-pipeline) |
| Docker Hub | [Container Image](https://hub.docker.com/r/rosesharon/dockerized-webapp-cicd-pipeline) |
| Live Application | [Render Deployment](https://dockerized-webapp-cicd-pipeline.onrender.com) |

## Documentation

See [Docs.md](Docs.md) for detailed technical documentation and implementation configuration.

## Conclusion

This project demonstrates an automated DevOps workflow integrating source control, containerization, CI/CD, container image publishing, cloud deployment, and application monitoring.


---

## Kubernetes Deployment

In addition to the Docker-based deployment and automated CI/CD workflow using GitHub Actions, Docker Hub, and Render, the project now includes a Kubernetes deployment configuration.

Kubernetes is used to demonstrate container orchestration, application scaling, service discovery, health checks, and deployment management.

The Kubernetes manifests are stored in the `k8s/` directory.

### Kubernetes Components

| Component | Purpose |
|---|---|
| Kubernetes | Container orchestration |
| Kind | Runs a local Kubernetes cluster |
| Deployment | Manages application Pods and replicas |
| Service | Exposes the application within the cluster |
| Ingress | Provides HTTP routing to the application |
| ConfigMap | Stores Nginx configuration |
| Secret | Stores authentication credentials |
| Traefik | Ingress controller |

### Kubernetes Repository Structure

```text
k8s/
├── deployment.yaml
├── service.yaml
├── ingress.yaml
└── nginx-config.yaml
```

### Deployment Configuration

The application is deployed in a Kubernetes namespace named `talent-forge`.

The Deployment is configured with two replicas to maintain multiple running instances of the web application. Kubernetes manages the Pods and replaces them when they become unavailable.

The application uses:

- Nginx Alpine as the web server.
- Container port `80`.
- Readiness and liveness probes.
- CPU and memory resource requests and limits.
- Rolling update deployment strategy.

### Accessing the Kubernetes Application

The application is exposed through a Kubernetes Service and an Ingress resource.

The Ingress uses the hostname:

```text
myapp.local
```

For local access, configure the Windows hosts file with:

```text
127.0.0.1 myapp.local
```

The Traefik Ingress controller can be accessed using port forwarding:

```powershell
kubectl port-forward -n traefik svc/traefik 8080:80
```

Then visit:

```text
http://myapp.local:8080
```

### Kubernetes Management Commands

Check cluster nodes:

```powershell
kubectl get nodes
```

View application Pods:

```powershell
kubectl get pods -n talent-forge
```

View Services:

```powershell
kubectl get services -n talent-forge
```

View Deployments:

```powershell
kubectl get deployments -n talent-forge
```

View Ingress resources:

```powershell
kubectl get ingress -n talent-forge
```

Apply Kubernetes manifests:

```powershell
kubectl apply -f k8s/
```

View application logs:

```powershell
kubectl logs -n talent-forge deployment/webapp
```

### Kubernetes Features Demonstrated

- Container orchestration using Kubernetes.
- Deployment management with multiple replicas.
- Service-based application access.
- Ingress routing through Traefik.
- Configuration management using ConfigMaps.
- Credential management using Kubernetes Secrets.
- Application health monitoring through readiness and liveness probes.
- Resource requests and limits.
- Rolling updates and self-healing.

### Relationship Between CI/CD and Kubernetes

The original CI/CD pipeline remains responsible for building and publishing Docker images and triggering deployment to Render.

The Kubernetes configuration extends the project by providing an additional environment for deploying and managing the containerized application.

The Kubernetes deployment is currently managed separately through Kubernetes manifests and `kubectl` commands; it is not represented as an automated deployment stage in the existing GitHub Actions workflow.

For the detailed Kubernetes configuration, deployment instructions, and verification procedures, see [Docs.md](Docs.md).

## Author

**Rose Sharon Anchi**

[GitHub Profile](https://github.com/rosesharonanchi)
