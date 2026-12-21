
# Technical Documentation

## Dockerized Web Application – End-to-End CI/CD Pipeline with Kubernetes


## 1. Project Overview

This document describes the technical architecture, configuration, deployment process, and monitoring implementation of the Dockerized Web Application CI/CD Pipeline.

The project integrates Docker, GitHub Actions, Docker Hub, Render, and UptimeRobot to automate the delivery and monitoring of a containerized web application.

**Project Repository:**  
https://github.com/rosesharonanchi/dockerized-webapp-cicd-pipeline

## 2. Infrastructure Architecture

The application follows a container-based deployment architecture.

### Architecture Diagram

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
                Docker Hub
                     |
                     v
             Render Deploy Hook
                     |
                     v
             Render Cloud Service
                     |
                     v
             Live Web Application
                     |
                     v
              UptimeRobot
                     |
                     v
             Email Notifications
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| GitHub | Source code hosting and version control |
| GitHub Actions | CI/CD workflow automation |
| Docker | Application containerization |
| Docker Hub | Container image storage |
| Render | Cloud deployment and hosting |
| UptimeRobot | Application availability monitoring |
| Nginx Alpine | Web server |

### Application Delivery Flow

1. Developers push application changes to GitHub.
2. GitHub Actions detects changes based on workflow triggers.
3. Docker Buildx prepares the image build environment.
4. The application is packaged into a Docker image.
5. The image is published to Docker Hub when changes are pushed to `main`.
6. GitHub Actions calls the Render deploy hook.
7. Render initiates deployment using the configured Docker image.
8. UptimeRobot monitors the public application endpoint.

---

## 3. Docker Containerization

Docker packages the application and its runtime environment into a portable container image.

The project uses Nginx Alpine to serve the static website.

### Dockerfile

```dockerfile
FROM nginx:alpine

COPY . /usr/share/nginx/html

EXPOSE 80
```

### Configuration Explanation

- `FROM nginx:alpine`: Uses the lightweight Nginx Alpine base image.
- `COPY . /usr/share/nginx/html`: Copies the application files into the Nginx web directory.
- `EXPOSE 80`: Documents the HTTP port used by the container.

### Building the Docker Image

Run the following command from the project directory:

```powershell
docker build -t dockerized-webapp-cicd-pipeline:latest .
```

This builds the image using the Dockerfile in the current directory.

### Running the Container

```powershell
docker run -d -p 8080:80 --name webapp-container dockerized-webapp-cicd-pipeline:latest
```

| Option | Description |
|---|---|
| `-d` | Runs the container in detached mode |
| `-p 8080:80` | Maps host port 8080 to container port 80 |
| `--name` | Assigns a name to the container |

The application is accessible at:

http://localhost:8080

### Container Management

Check running containers:

```powershell
docker ps
```

View container logs:

```powershell
docker logs webapp-container
```

Stop the container:

```powershell
docker stop webapp-container
```

Remove the container:

```powershell
docker rm webapp-container
```

List available images:

```powershell
docker images
```

---

## 4. Source Code Management

Git and GitHub manage the application source code and version history.

The repository uses feature branches and pull requests to organize changes before they are integrated into the main branch.

### Branching Workflow

```text
          Main Branch
               |
               v
         Feature Branch
               |
               v
          Code Changes
               |
               v
          Git Commit
               |
               v
          Push to GitHub
               |
               v
          Pull Request
               |
               v
         Review and Merge
               |
               v
          Main Branch
```

### Common Git Commands

Check repository status:

```powershell
git status
```

Create a feature branch:

```powershell
git checkout -b update-project
```

Stage and commit changes:

```powershell
git add .
git commit -m "Update project configuration"
```

Push the branch:

```powershell
git push -u origin update-project
```

After pushing, create a pull request on GitHub to merge the changes into `main`.

---

## 5. CI/CD Pipeline with GitHub Actions

GitHub Actions automates Docker image building, publishing, and deployment triggering.

### Workflow Location

```text
.github/workflows/docker-build.yml
```

### Workflow Triggers

| Trigger | Behavior |
|---|---|
| Push to `main` | Builds and publishes the Docker image |
| Pull request to `main` | Builds the image for validation without publishing |
| `workflow_dispatch` | Allows manual workflow execution |

### Pipeline Stages

**1. Source Checkout**

The checkout action retrieves the repository contents so the workflow can access the application files and Dockerfile.

**2. Docker Buildx Setup**

Configures Docker Buildx for building the container image.

**3. Docker Hub Authentication**

Authenticates with Docker Hub using GitHub repository secrets. Authentication is skipped for pull request builds.

**4. Docker Image Build**

Executes the Dockerfile to package the application into a container image.

**5. Image Publishing**

Publishes the image to Docker Hub when code is pushed to `main`.

**6. Render Deployment Trigger**

Calls the Render deploy hook after successful image publishing.

### Docker Image Tagging

The pipeline uses two image tags:

| Tag | Purpose |
|---|---|
| `latest` | Identifies the latest published image |
| Git commit SHA | Identifies the exact source revision used for the build |

Commit SHA tagging supports image traceability and helps identify the source code associated with a particular build.

### GitHub Actions Secrets

The following secrets are configured under:

**GitHub Repository → Settings → Secrets and variables → Actions**

| Secret | Description |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub account username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |
| `RENDER_DEPLOY_HOOK` | Render deployment hook URL |

These credentials allow the workflow to authenticate with external services without exposing sensitive information in the repository.

---

## 6. Docker Hub Integration

Docker Hub serves as the container image registry.

It stores the image produced by GitHub Actions and makes it available to the Render deployment service.

### Docker Hub Repository

https://hub.docker.com/r/rosesharon/dockerized-webapp-cicd-pipeline

### Published Image

```text
rosesharon/dockerized-webapp-cicd-pipeline:latest
```

### Pulling the Image

```powershell
docker pull rosesharon/dockerized-webapp-cicd-pipeline:latest
```

### Verifying the Image

```powershell
docker images
```

The output should display the published repository and its associated image tag.

### Why Docker Hub Is Used

Docker Hub separates application source code from the built container image.

This allows deployment platforms to retrieve a ready-to-run image without building the application directly from its source repository.

---

## 7. Cloud Deployment with Render

Render hosts the application using the Docker image published to Docker Hub.

### Deployment Configuration

The Render service is configured to use:

```text
docker.io/rosesharon/dockerized-webapp-cicd-pipeline:latest
```

Render retrieves the image from Docker Hub and runs the Nginx container as a web service.

### Automated Deployment Using a Deploy Hook

A Render deploy hook is stored in GitHub repository secrets under:

```text
RENDER_DEPLOY_HOOK
```

After the Docker image is successfully published, GitHub Actions calls the deploy hook to initiate deployment.

**Deployment sequence:**

1. GitHub Actions builds the image.
2. The image is pushed to Docker Hub.
3. The workflow calls the Render deploy hook.
4. Render initiates a new deployment using the configured image.
5. The application becomes available through its public URL after successful deployment.

**Important:** Updating a Docker image tag in Docker Hub does not automatically guarantee that an image-backed Render service will redeploy. The deploy hook provides the deployment trigger.

### Live Application

https://dockerized-webapp-cicd-pipeline.onrender.com

### Deployment Verification

Verify the deployment by checking:

- The Render deployment status.
- The availability of the public application URL.
- Whether the website loads correctly.
- Whether the latest application changes are reflected.

---

## 8. Application Monitoring with UptimeRobot

UptimeRobot monitors the availability of the deployed application.

### Monitor Configuration

| Setting | Configuration |
|---|---|
| Monitor Type | HTTP(s) |
| Target | Render public application URL |
| Alert Method | Email notifications |

### Monitoring Process

UptimeRobot periodically sends HTTP requests to the configured application endpoint.

The monitoring service evaluates the response to determine whether the application is available.

When an outage is detected, an alert is sent through the configured notification channel.

### Monitoring Capabilities

- Application availability checks.
- Uptime tracking.
- Response-time visibility.
- Downtime detection.
- Email notifications for downtime.
- Recovery notifications when service availability returns.

### Monitoring Verification

Verify the monitor through the UptimeRobot dashboard.

Confirm that:

- The monitor is active.
- The configured application URL is correct.
- The endpoint responds successfully.
- Email notifications are configured.

---

## 9. Testing and Verification

The following checks validate the major components of the deployment infrastructure.

| Component | Verification | Expected Result |
|---|---|---|
| Docker | `docker images` | Application image exists |
| Container | `docker ps` | Container is running |
| Local application | `http://localhost:8080` | Website loads |
| GitHub Actions | Repository Actions tab | Workflow succeeds |
| Docker Hub | Image repository | Published image is available |
| Render | Public application URL | Application is accessible |
| UptimeRobot | Monitoring dashboard | Monitor is active |

### End-to-End Pipeline Validation

A complete validation should confirm that:

1. A code change is pushed to `main`.
2. GitHub Actions executes successfully.
3. A new Docker image is published.
4. The Render deploy hook is called.
5. Render completes the deployment.
6. The public application is accessible.
7. UptimeRobot continues monitoring the endpoint.

---

## 10. Troubleshooting

### Docker Build Failure

**Possible causes:**
- Docker Desktop is not running.
- The Dockerfile contains an invalid instruction.
- Required application files are missing.

**Verification:**

```powershell
docker version
docker build -t dockerized-webapp-cicd-pipeline:latest .
```

### Container Is Not Running

Check container status:

```powershell
docker ps -a
```

Inspect container logs:

```powershell
docker logs webapp-container
```

### Local Application Is Not Accessible

Verify the container and port mapping:

```powershell
docker port webapp-container
```

The expected mapping is host port `8080` to container port `80`.

### GitHub Actions Authentication Failure

Verify that:

- `DOCKERHUB_USERNAME` is correct.
- `DOCKERHUB_TOKEN` is valid.
- Repository secrets are configured correctly.

### Docker Image Is Not Published

Check the GitHub Actions execution logs and confirm that:

- The workflow runs on a push to `main`.
- Docker Hub authentication succeeds.
- The image publishing step completes successfully.

### Render Deployment Does Not Update

Verify that:

- The image was successfully published.
- Render references the correct Docker image.
- The deploy hook secret is configured.
- The deployment trigger succeeds.

### UptimeRobot Reports Downtime

Check the Render service status and confirm that the public application URL is correct and accessible.

---

## 11. Security and Operational Practices

The project follows these security practices:

- Store sensitive credentials in GitHub Actions secrets.
- Use Docker Hub access tokens for authentication.
- Never commit access tokens or deployment hook URLs.
- Keep sensitive configuration outside source-controlled files.
- Use commit SHA image tags for build traceability.
- Validate pull request builds without publishing images.

For production environments, additional measures such as dependency scanning, image vulnerability scanning, and restricted deployment permissions can strengthen the pipeline.

---

## 12. Maintenance and Future Improvements

The implementation can be extended through:

- Automated application testing before image publishing.
- Docker image vulnerability scanning.
- Dependency and security scanning.
- Deployment rollback procedures.
- Infrastructure as Code using Terraform.
- Centralized application logging.
- More advanced monitoring and alerting.

These improvements can increase deployment reliability, security, and operational visibility.

---

## 13. Conclusion

This project demonstrates an integrated DevOps delivery workflow covering source code management, Docker containerization, automated image publishing, cloud deployment, and application monitoring.

The combination of GitHub Actions, Docker, Docker Hub, Render, and UptimeRobot provides a repeatable approach to delivering and maintaining containerized web applications.

---

---

## 14. Kubernetes Container Orchestration

In addition to the existing Docker and CI/CD implementation, the project now includes Kubernetes configuration for deploying and managing the containerized web application.

The Kubernetes implementation demonstrates how an application packaged as a Docker image can be deployed into a cluster, managed through Kubernetes resources, and exposed through a Service and Ingress controller.

The local Kubernetes environment is created using Kind (Kubernetes in Docker).

### 14.1 Kubernetes Architecture

The Kubernetes deployment follows this structure:

```text
                 Developer
                     |
                     v
              Docker Image
                     |
                     v
              Kind Cluster
                     |
                     v
             talent-forge Namespace
                     |
                     v
                Deployment
                     |
                     v
                Application
                   Pods
                     |
                     v
                  Service
                     |
                     v
                 Ingress
                     |
                     v
                  Traefik
                     |
                     v
              myapp.local
```

The application runs inside Kubernetes Pods. A Deployment manages the desired number of replicas, while a Service provides a stable internal endpoint.

Ingress provides HTTP routing, and Traefik acts as the Ingress controller that handles incoming requests.

### 14.2 Kubernetes Technology Stack

| Technology | Responsibility |
|---|---|
| Kubernetes | Container orchestration |
| Kind | Local Kubernetes cluster |
| kubectl | Kubernetes command-line management |
| Deployment | Pod lifecycle and replica management |
| Service | Stable application networking |
| Ingress | HTTP routing |
| Traefik | Ingress controller |
| ConfigMap | Nginx configuration management |
| Secret | Authentication credential storage |

### 14.3 Kubernetes Directory Structure

The Kubernetes configuration files are stored in the repository's `k8s/` directory.

```text
k8s/
├── deployment.yaml
├── service.yaml
├── ingress.yaml
└── nginx-config.yaml
```

Each manifest defines a Kubernetes resource.

| Manifest | Resource | Responsibility |
|---|---|---|
| `deployment.yaml` | Deployment | Defines the application Pods and replica configuration |
| `service.yaml` | Service | Provides a stable network endpoint for the application |
| `ingress.yaml` | Ingress | Defines HTTP routing to the application |
| `nginx-config.yaml` | ConfigMap | Stores the Nginx server configuration |

The Kubernetes Secret named `webapp-auth` stores the authentication credentials separately from the application configuration.

### 14.4 Creating the Kind Cluster

Kind allows Kubernetes to run locally using Docker containers as cluster nodes.

Create the cluster:

```powershell
kind create cluster --name kind
```

Check that the cluster is available:

```powershell
kubectl cluster-info
```

Verify the cluster nodes:

```powershell
kubectl get nodes
```

The node should appear in a Ready state before deploying the application.

If the cluster already exists, it does not need to be created again.

### 14.5 Creating the Application Namespace

A Kubernetes namespace provides logical separation for application resources.

The project uses:

```text
talent-forge
```

Create the namespace:

```powershell
kubectl create namespace talent-forge
```

If the namespace already exists, continue without recreating it.

Verify the namespace:

```powershell
kubectl get namespaces
```

Using a dedicated namespace makes it easier to manage and inspect the application's resources without mixing them with unrelated workloads.

### 14.6 Deploying the Application

The application is deployed using the Kubernetes manifests stored in the `k8s/` directory.

Apply the configuration:

```powershell
kubectl apply -f k8s/
```

This creates or updates the Kubernetes resources defined in the manifests.

Verify the Deployment:

```powershell
kubectl get deployments -n talent-forge
```

Check the Pods:

```powershell
kubectl get pods -n talent-forge
```

Check the Services:

```powershell
kubectl get services -n talent-forge
```

The Deployment is configured to maintain two application replicas.

This means Kubernetes attempts to keep two application Pods running. If a Pod becomes unavailable, the Deployment controller works to restore the desired replica count.

### 14.7 Kubernetes Deployment Configuration

The application Deployment is named:

```text
webapp
```

Its configuration includes:

| Setting | Configuration |
|---|---|
| Deployment name | `webapp` |
| Namespace | `talent-forge` |
| Replicas | 2 |
| Container port | 80 |
| Base image | Nginx Alpine |
| CPU request | 100m |
| Memory request | 64Mi |
| CPU limit | 500m |
| Memory limit | 256Mi |

#### Resource Requests and Limits

Resource requests define the minimum CPU and memory resources Kubernetes uses when scheduling the application container.

Resource limits define the maximum CPU and memory the container can consume.

These settings help prevent the application from consuming excessive cluster resources.

#### Rolling Update Strategy

The Deployment uses a rolling update strategy.

The configuration includes:

- `maxSurge: 1`
- `maxUnavailable: 0`
- `minReadySeconds: 5`

During an update, Kubernetes can create an additional Pod while replacing the existing Pods.

Setting `maxUnavailable` to zero helps maintain the desired availability during the update process, provided the cluster has sufficient resources and the replacement Pods become ready.

### 14.8 Kubernetes Service

The Service is named:

```text
webapp-service
```

It provides a stable network endpoint for the application Pods.

Instead of requiring clients to communicate with individual Pod IP addresses, the Service forwards traffic to the Pods selected by its configuration.

The application uses port `80`.

Verify the Service:

```powershell
kubectl get svc -n talent-forge
```

To access the application directly through the Service using port forwarding:

```powershell
kubectl port-forward -n talent-forge svc/webapp-service 8081:80
```

Then visit:

```text
http://localhost:8081
```

This provides a way to test the application without using Ingress.

### 14.9 Ingress and Traefik Configuration

Ingress provides HTTP routing to services inside the Kubernetes cluster.

The project uses an Ingress resource named:

```text
webapp-ingress
```

The configured hostname is:

```text
myapp.local
```

Traefik acts as the Ingress controller and handles requests routed through the Ingress resource.

Verify the Ingress:

```powershell
kubectl get ingress -n talent-forge
```

Check the Traefik namespace:

```powershell
kubectl get pods -n traefik
```

#### Local Hostname Configuration

On Windows, edit the hosts file using administrator privileges:

```text
C:\Windows\System32\drivers\etc\hosts
```

Add:

```text
127.0.0.1 myapp.local
```

This maps the local hostname to the loopback address.

#### Accessing the Application Through Traefik

Use port forwarding to expose the Traefik Service locally:

```powershell
kubectl port-forward -n traefik svc/traefik 8080:80
```

Keep the port-forwarding terminal running.

Open another terminal or browser and visit:

```text
http://myapp.local:8080
```

This sends the request through the local hostname to the Traefik Ingress controller, which routes it to the application Service.

### 14.10 Nginx Configuration Using ConfigMap

The project uses a ConfigMap named:

```text
nginx-config
```

A ConfigMap allows application configuration to be stored separately from the container image.

The Nginx configuration is mounted into the container at:

```text
/etc/nginx/conf.d/default.conf
```

The configuration includes a health-check endpoint:

```text
/healthz
```

This endpoint returns an HTTP 200 response and is excluded from Basic Authentication so Kubernetes can check application health without requiring login credentials.

The configuration is mounted using `subPath`.

**Important:** Changes to a ConfigMap mounted through `subPath` are not automatically reflected in the running container. Restart the Deployment after updating the configuration:

```powershell
kubectl rollout restart deployment/webapp -n talent-forge
```

Check the rollout:

```powershell
kubectl rollout status deployment/webapp -n talent-forge
```

### 14.11 Kubernetes Secret and Basic Authentication

The project uses a Kubernetes Secret named:

```text
webapp-auth
```

The Secret stores the authentication credential used by the Nginx configuration.

The password file is generated using the Apache HTTP Server utility:

```powershell
docker run --rm -it httpd:alpine htpasswd -nB talentadmin
```

The generated credential can be saved to a temporary file and used when creating the Kubernetes Secret.

For example, after saving the generated output to:

```text
$env:TEMP\talent-forge.htpasswd
```

Create the Secret:

```powershell
kubectl create secret generic webapp-auth `
  --from-file=.htpasswd="$env:TEMP\talent-forge.htpasswd" `
  -n talent-forge
```

Verify that the Secret exists:

```powershell
kubectl get secrets -n talent-forge
```

Kubernetes Secrets provide a separate resource for sensitive configuration. However, Base64 encoding is not encryption. Access to Secrets should be restricted, and production environments should use appropriate encryption and access-control mechanisms.

### 14.12 Application Health Checks

Kubernetes uses readiness and liveness probes to monitor the application container.

Both probes use the `/healthz` endpoint.

**Readiness probe**

The readiness probe checks whether the application is ready to receive traffic.

If the application is not ready, Kubernetes removes the Pod from the Service's available endpoints until it becomes ready again.

**Liveness probe**

The liveness probe checks whether the application is still functioning.

If the liveness probe repeatedly fails, Kubernetes can restart the container.

These checks help Kubernetes respond to application failures instead of relying only on whether a container process is running.

### 14.13 Verifying Application Health

Check the application Pods:

```powershell
kubectl get pods -n talent-forge
```

Inspect the Deployment:

```powershell
kubectl describe deployment webapp -n talent-forge
```

Inspect an individual Pod:

```powershell
kubectl describe pod <pod-name> -n talent-forge
```

View application logs:

```powershell
kubectl logs -n talent-forge deployment/webapp
```

Check the health endpoint through the Service:

```powershell
kubectl port-forward -n talent-forge svc/webapp-service 8081:80
```

In another terminal:

```powershell
curl.exe -i http://localhost:8081/healthz
```

The expected response is HTTP 200.

### 14.14 Self-Healing Verification

One of Kubernetes' important capabilities is self-healing.

The Deployment controller continuously compares the actual number of running Pods with the desired replica count.

To test this behavior, first list the application Pods:

```powershell
kubectl get pods -n talent-forge
```

Delete one application Pod:

```powershell
kubectl delete pod <pod-name> -n talent-forge
```

Then check the Pods again:

```powershell
kubectl get pods -n talent-forge
```

Kubernetes should create a replacement Pod to restore the desired replica count.

This demonstrates how the Deployment controller maintains the application's desired state.

### 14.15 Rolling Update Verification

A rolling update replaces application Pods gradually rather than intentionally removing all replicas at once.

Restart the Deployment:

```powershell
kubectl rollout restart deployment/webapp -n talent-forge
```

Monitor the rollout:

```powershell
kubectl rollout status deployment/webapp -n talent-forge
```

Check the Pods:

```powershell
kubectl get pods -n talent-forge
```

The rollout status command helps confirm whether the Deployment has completed its update.

For an availability test, repeatedly send HTTP requests to the application while the restart is taking place and observe whether successful responses continue.

### 14.16 Kubernetes Troubleshooting

#### Pods Are Not Starting

Check Pod status:

```powershell
kubectl get pods -n talent-forge
```

Inspect the affected Pod:

```powershell
kubectl describe pod <pod-name> -n talent-forge
```

Review container logs:

```powershell
kubectl logs <pod-name> -n talent-forge
```

Possible causes include image pull failures, configuration errors, resource constraints, or failed health checks.

#### Service Is Not Accessible

Check the Service:

```powershell
kubectl get svc -n talent-forge
```

Check the Pod labels and endpoints:

```powershell
kubectl get endpoints -n talent-forge
```

Verify that the Service selector matches the labels on the application Pods.

#### Ingress Is Not Routing Requests

Check the Ingress:

```powershell
kubectl get ingress -n talent-forge
```

Inspect Traefik:

```powershell
kubectl get pods -n traefik
kubectl get svc -n traefik
```

Also verify the local hosts file entry and the Traefik port-forwarding process.

#### Configuration Changes Are Not Applied

If the Nginx ConfigMap was updated, restart the Deployment because the configuration is mounted using `subPath`:

```powershell
kubectl rollout restart deployment/webapp -n talent-forge
```

### 14.17 Kubernetes Verification Checklist

| Component | Verification | Expected Result |
|---|---|---|
| Kind | `kubectl get nodes` | Cluster node is Ready |
| Namespace | `kubectl get namespaces` | `talent-forge` exists |
| Deployment | `kubectl get deployments -n talent-forge` | Deployment is available |
| Pods | `kubectl get pods -n talent-forge` | Two replicas are running and Ready |
| Service | `kubectl get svc -n talent-forge` | Service exists |
| Ingress | `kubectl get ingress -n talent-forge` | Ingress resource exists |
| ConfigMap | `kubectl get configmap -n talent-forge` | Nginx configuration exists |
| Secret | `kubectl get secrets -n talent-forge` | Authentication Secret exists |
| Health check | Request `/healthz` | HTTP 200 |
| Self-healing | Delete an application Pod | Replacement Pod is created |
| Rolling update | Restart Deployment | Rollout completes successfully |
| Application access | Visit `http://myapp.local:8080` | Website loads through Ingress |

### 14.18 Relationship Between the Existing CI/CD Pipeline and Kubernetes

The original project pipeline remains responsible for:

1. Managing source code through GitHub.
2. Building the Docker image using GitHub Actions.
3. Publishing the image to Docker Hub.
4. Triggering Render deployment through the deploy hook.
5. Monitoring the public Render application using UptimeRobot.

The Kubernetes implementation extends the project by introducing a separate environment for container orchestration.

It demonstrates how the application can also be deployed and managed using Kubernetes resources such as Deployments, Services, Ingress, ConfigMaps, and Secrets.

**Current implementation distinction:** The existing GitHub Actions workflow documents automated Docker image publishing and Render deployment. The Kubernetes deployment is managed separately using Kind and `kubectl`; automatic deployment to Kubernetes has not been established as part of that workflow.

This distinction keeps the documented CI/CD process accurate while showing the additional Kubernetes capabilities implemented in the project.

---

## 15. Updated Project Conclusion

The project demonstrates an end-to-end DevOps implementation covering source code management, Docker containerization, automated CI/CD, container image publishing, cloud deployment, application monitoring, and Kubernetes orchestration.

GitHub Actions automates the original image build and publishing workflow, Docker Hub stores the container image, Render provides cloud hosting, and UptimeRobot monitors application availability.

The additional Kubernetes implementation extends the project with container orchestration, replica management, service networking, Ingress routing, configuration management, health checks, rolling updates, and self-healing.

Together, these components demonstrate practical experience across application delivery, deployment automation, cloud hosting, monitoring, and container orchestration.

---

## Project Information

**Project:** Dockerized Web Application – End-to-End CI/CD Pipeline with Kubernetes

**Author:** Rose Sharon Anchi

**GitHub:**  
https://github.com/rosesharonanchi

**Repository:**  
https://github.com/rosesharonanchi/dockerized-webapp-cicd-pipeline

**Docker Hub:**  
https://hub.docker.com/r/rosesharon/dockerized-webapp-cicd-pipeline

**Live Application:**  
https://dockerized-webapp-cicd-pipeline.onrender.com

