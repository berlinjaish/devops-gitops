# AWS GitOps - Continuous Deployment on Amazon EKS

![AWS](https://img.shields.io/badge/AWS-EKS-FF9900)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5)
![Argo CD](https://img.shields.io/badge/Argo_CD-GitOps-EF7B4D)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C)
![Grafana](https://img.shields.io/badge/Grafana-Observability-F46800)

## Overview

This repository manages the desired application state for the Cloud-Native CI/CD Platform on AWS (DevSecOps + GitOps). Jenkins publishes security-scanned Docker images to Amazon ECR and updates the Kubernetes manifests in this repository. Argo CD reconciles those manifests with Amazon EKS, enabling automated deployment, Git-based rollback and declarative scaling.

## Project Repositories

| Repository | Purpose |
|---|---|
| [devops-infra](https://github.com/berlinjaish/devops-infra) | Terraform infrastructure and complete project documentation |
| [devops-app](https://github.com/berlinjaish/devops-app) | Flask application, tests, Dockerfile and Jenkins pipeline |
| [devops-gitops](https://github.com/berlinjaish/devops-gitops) | Kubernetes manifests, Argo CD and monitoring configuration |

## Architecture

![AWS CI/CD Architecture](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/docs/aws-cicd-architecture.png)

The diagram is illustrative; the Terraform code and Kubernetes manifests define the implemented configuration.

## Technology Stack

| Technology | Purpose |
|---|---|
| GitHub | Version-controlled desired state |
| Jenkins | CI and automated manifest updates |
| Trivy | Upstream vulnerability gates |
| Amazon ECR | Private container image registry |
| Amazon EKS | Managed Kubernetes platform |
| Argo CD | GitOps continuous deployment |
| Kubernetes | Application orchestration and health checks |
| Helm | Monitoring stack installation |
| Prometheus | Metrics collection |
| Grafana | Application observability |

## Repository Structure

```text
devops-gitops/
├── argocd-app.yaml
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── servicemonitor.yaml
├── monitoring/
│   └── grafana-dashboard.json
└── README.md
```

## GitOps Workflow

1. A developer pushes application changes to the application repository.
2. Jenkins executes unit tests and Trivy security scans.
3. Jenkins builds and publishes an approved container image to Amazon ECR.
4. Jenkins commits the image tag and application version to this repository.
5. Argo CD detects changes in the main branch and synchronizes the k8s directory.
6. Kubernetes rolls out the application using the desired image.
7. Prometheus collects metrics and Grafana visualizes application performance.

Jenkins does not directly deploy the application to Kubernetes. Git is the source of truth for the application deployment.

## Kubernetes Deployment

| Configuration | Value |
|---|---|
| Cluster | devops-eks |
| AWS Region | ap-south-1 (Mumbai) |
| Namespace | demo |
| Deployment | devops-app |
| Desired Replicas | 2 |
| Container Port | 5000 |
| Image Registry | Amazon ECR |
| CPU Request / Limit | 50m / 250m |
| Memory Request / Limit | 64Mi / 128Mi |
| Readiness Probe | HTTP /health |
| Liveness Probe | HTTP /health |

Readiness probes determine whether a pod can receive traffic. Liveness probes allow Kubernetes to restart an unhealthy container.

## Kubernetes Service

| Configuration | Value |
|---|---|
| Service Name | devops-app |
| Service Type | LoadBalancer |
| Service Port | 80 |
| Target Port | 5000 |
| Selector | app: devops-app |

The Service provisioned an internet-facing AWS Classic Load Balancer during the lab. Both application replicas were validated, and the application, health and metrics endpoints returned HTTP 200.

## Argo CD Configuration

| Configuration | Value |
|---|---|
| Application | devops-app |
| Argo CD Namespace | argocd |
| Source Repository | berlinjaish/devops-gitops |
| Target Revision | main |
| Source Path | k8s |
| Destination Namespace | demo |
| Automated Sync | Enabled |
| Self-Healing | Enabled |
| Pruning | Enabled |
| CreateNamespace | Enabled |

### Automated Synchronization

Argo CD compares the desired state in Git with the live Kubernetes resources and automatically applies detected changes.

### Self-Healing and Pruning

Self-healing is configured to reconcile live resource drift. Automated pruning is configured to remove managed resources that are removed from Git. These settings are enabled; independent pruning test evidence is not claimed.

## Application Release Management

Jenkins uses the build number and short Git commit hash to create traceable container image tags. It also reads the application VERSION file and updates APP_VERSION in the deployment manifest.

| Build | Image Tag |
|---|---|
| 1 | 1-9e1dd78 |
| 2 | 2-440cb1b |
| 3 | 3-a4a892b |
| 4 | 4-6f1e54b |
| 5 | 5-6f1e54b |

## Git-Based Rollback

The application was upgraded from version 1.0.0 to 2.0.0 and subsequently restored using a Git revert commit.

| Configuration | Before Rollback | After Rollback |
|---|---|---|
| Application Version | 2.0.0 | 1.0.0 |
| Image Tag | 5-6f1e54b | 3-a4a892b |
| Application Health | Healthy | Healthy |

Rollback commit: `f145d4f`.

Argo CD automatically synchronized the reverted configuration. No container rebuild or manual Argo CD synchronization was required. Exact rollback duration and downtime were not measured.

## Declarative Application Scaling

Application replicas were changed through Git rather than direct manual scaling of the live Deployment.

| Test | Desired Replicas | Git Commit | Result |
|---|---|---|---|
| Scale Up | 5 | 0c74be5 | PASS |
| Scale Down | 2 | 6679ed3 | PASS |

This validates Git-driven replica management. Horizontal Pod Autoscaling is not implemented.

## Monitoring and Observability

The kube-prometheus-stack was installed using Helm in the monitoring namespace. The ServiceMonitor enables Prometheus to discover application metrics.

| ServiceMonitor Configuration | Value |
|---|---|
| Name | devops-app |
| Namespace | demo |
| Release Label | monitoring |
| Service Selector | app: devops-app |
| Port Name | http |
| Metrics Path | /metrics |
| Scrape Interval | 15s |

Both application targets were verified as UP.

### Grafana Dashboard

Dashboard: **AWS DevOps - Application Monitoring**

Reusable dashboard configuration: [grafana-dashboard.json](monitoring/grafana-dashboard.json).

| Panel | Purpose |
|---|---|
| Total Application Requests | Current scraped request counter sum |
| Application Request Rate | Requests per second |
| Healthy Application Pods | Successfully scraped application targets |
| Application CPU Usage | CPU consumption per pod |
| Application Memory Usage | Memory consumption per pod |

### PromQL Queries

Total requests:

```promql
sum(app_requests_total{namespace="demo",job="devops-app"})
```

Request rate:

```promql
sum(rate(app_requests_total{namespace="demo",job="devops-app"}[5m]))
```

Available scrape targets:

```promql
sum(up{namespace="demo",job="devops-app"})
```

CPU usage per pod:

```promql
sum(rate(container_cpu_usage_seconds_total{namespace="demo",container="devops-app"}[5m])) by (pod)
```

Memory usage per pod:

```promql
sum(container_memory_working_set_bytes{namespace="demo",container="devops-app"}) by (pod)
```

The request counter tracks the root endpoint and can reset when pods restart. The UP metric indicates successful scraping, not Kubernetes readiness directly.

## Getting Started

### Prerequisites

- AWS infrastructure provisioned using the devops-infra repository.
- Amazon EKS cluster and configured kubectl access.
- Amazon ECR repository containing a valid application image.
- Jenkins configured to update this repository.
- Helm installed.

The original AWS infrastructure and ECR images were deleted after validation. Before redeployment, recreate the infrastructure, publish a new image and update the manifest to reference the available registry and image tag.

### Configure EKS Access

```bash
aws eks update-kubeconfig --region ap-south-1 --name devops-eks --profile devops
kubectl get nodes
```

### Install Monitoring

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack --version 94.2.2 --namespace monitoring --create-namespace --wait --timeout 15m
```

Install monitoring before synchronizing the application so the ServiceMonitor CRD is available.

### Install Argo CD

```bash
kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
kubectl apply --server-side -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.3/manifests/install.yaml
kubectl get pods -n argocd
```

The original lab used Argo CD v3.6.3. The server-side apply command is a suggested reproducible installation approach; this exact full-install command was not separately tested.

### Deploy the GitOps Application

```bash
git clone https://github.com/berlinjaish/devops-gitops.git
cd devops-gitops
kubectl apply -f argocd-app.yaml
kubectl get applications -n argocd
kubectl rollout status deployment/devops-app -n demo --timeout=180s
kubectl get pods,svc -n demo
```

### Validate Application Endpoints

```bash
LB_URL=$(kubectl get svc devops-app -n demo -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl "http://${LB_URL}/"
curl "http://${LB_URL}/health"
curl "http://${LB_URL}/metrics"
```

### Access Monitoring Interfaces

Run each port-forward command in a separate terminal.

```bash
kubectl port-forward -n argocd svc/argocd-server 8081:443
```

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

| Interface | Local URL |
|---|---|
| Argo CD | https://localhost:8081 |
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |

Import the reusable Grafana JSON dashboard and select the configured Prometheus data source if prompted.

## Troubleshooting Experience

During validation, the Argo CD ApplicationSet controller entered CrashLoopBackOff because the ApplicationSet CRD was missing. The missing CRD was installed using server-side apply, and the controller was restarted. All Argo CD pods subsequently reached Running status and the application remained Synced and Healthy. The underlying reason for the original CRD omission was not established.

## Testing and Validation

| Validation | Result |
|---|---|
| EKS Worker Nodes | 2 Ready |
| Argo CD Application | Synced and Healthy |
| Application Replicas | 2 Running |
| Automated GitOps Update | PASS |
| Application Upgrade | PASS |
| Git-Based Rollback | PASS |
| Scale Up: 2 to 5 | PASS |
| Scale Down: 5 to 2 | PASS |
| Application Endpoint | HTTP 200 |
| Health Endpoint | HTTP 200 |
| Metrics Endpoint | HTTP 200 |
| Prometheus Targets | 2/2 UP |
| Grafana Dashboard | PASS |
| Upstream Negative Security Gate Test | PASS |

## Screenshot Evidence

### Automated GitOps Update

![GitOps Update](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/screenshots/33-jenkins-automated-gitops-update.png)

### Argo CD Application Status

![Argo CD](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/screenshots/34-argocd-application-synced-healthy.png)

### Deployment History and Rollback

![Rollback](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/screenshots/35-argocd-deployment-history-rollback.png)

### Prometheus Application Targets

![Prometheus](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/screenshots/36-prometheus-application-targets-up.png)

### Grafana Application Dashboard

![Grafana](https://raw.githubusercontent.com/berlinjaish/devops-infra/main/screenshots/37-grafana-application-monitoring-dashboard.png)

## Security Practices

- Private ECR repository with immutable image tags.
- Upstream Jenkins vulnerability gates using Trivy.
- Non-root application container configuration.
- Application resource requests and limits.
- Readiness and liveness probes.
- Version-controlled deployment configuration.
- Jenkins-managed GitHub credentials.
- Local port-forward access to monitoring interfaces.

## Project Status and Cleanup

The GitOps deployment, monitoring, application upgrade, rollback and scaling tests were completed successfully. The AWS lab infrastructure was subsequently destroyed to reduce ongoing charges. This repository preserves the deployment configuration and monitoring dashboard for future use.

## Known Limitations

- The application used a public HTTP LoadBalancer for demonstration.
- Production HTTPS and application authentication are not implemented.
- The EKS public API endpoint requires tighter access restrictions for production use.
- Automated scaling, progressive delivery and external secret management are not implemented.
- Exact end-to-end deployment latency and rollback downtime were not measured.
- Security gates enforce configured thresholds rather than guaranteeing vulnerability-free software.
- The original container images are no longer available following ECR cleanup.

## Future Enhancements

- HTTPS with ACM and Route 53.
- Horizontal Pod Autoscaler.
- Kustomize environment overlays.
- External Secrets integration.
- Argo Rollouts for progressive delivery.
- Production alerting and notification policies.
- Kubernetes network policies and tighter access controls.

## Learning Outcomes

- Declarative Kubernetes configuration.
- GitOps continuous deployment using Argo CD.
- Automated application version management.
- Git-based rollback and scaling.
- Kubernetes health probes and resource management.
- Prometheus ServiceMonitor configuration.
- Grafana dashboard development.
- Kubernetes controller troubleshooting.

## Author

**Berlin Jaish**

BE Cyber Security Engineering

Cloud, DevOps and Cloud Security Enthusiast

GitHub: [berlinjaish](https://github.com/berlinjaish)

---

Part of the Cloud-Native CI/CD Platform on AWS (DevSecOps + GitOps) portfolio project.
