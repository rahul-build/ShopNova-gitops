# ShopNova GitOps

Kubernetes deployment configuration for ShopNova on AWS EKS.

## Architecture

GitHub Actions
    |
    v
Docker Hub
    |
    v
ShopNova-gitops
    |
    v
ArgoCD
    |
    v
AWS EKS
    |
    +-- React Frontend
    +-- FastAPI Backend
    +-- PostgreSQL
    |
    +-- Prometheus
    +-- Grafana
    +-- Alertmanager

## Repository Structure

- kubernetes/base: Application Kubernetes resources.
- kubernetes/overlays/dev: Development environment configuration.
- kubernetes/storage: AWS EBS StorageClass.
- kubernetes/monitoring: Prometheus rules and Grafana dashboard.
- argocd/applications: ArgoCD Application definitions.

## GitOps Workflow

1. Developer pushes changes to ShopNova-app.
2. GitHub Actions validates and builds the application.
3. Trivy scans files and container images.
4. Docker images are pushed to Docker Hub with commit SHA tags.
5. CI updates image tags in this repository.
6. ArgoCD detects changes and deploys them to EKS.

## ArgoCD Configuration

- Application: shopnova-dev
- Branch: main
- Path: kubernetes/overlays/dev
- Auto-sync: Enabled
- Self-heal: Enabled
- Pruning: Disabled

## Observability

Monitoring uses kube-prometheus-stack.

Components:
- Prometheus
- Grafana
- Alertmanager
- Node Exporter
- kube-state-metrics

FastAPI exposes application metrics at /metrics.

Prometheus scrapes the backend through a ServiceMonitor.

Grafana dashboard:
- HTTP request count and rate
- Backend availability
- HTTP status codes
- HTTP 5xx rate
- P95 request latency

Four Prometheus alert rules monitor backend availability, scraping, errors and latency.

Alertmanager notification delivery is not yet configured.

## Security and Secrets

Credentials are stored in Kubernetes Secrets, not committed to Git.

Required secrets:
- postgres-secret in shopnova
- grafana-admin in monitoring

## Validation Commands

kubectl kustomize kubernetes/overlays/dev

kubectl kustomize kubernetes/monitoring

kubectl get pods -n shopnova

kubectl get pods -n monitoring

kubectl get prometheusrules -n monitoring

## Operational Notes

- Use immutable image tags.
- Review changes before merging.
- Preserve Terraform remote state.
- Check EBS volumes before deleting infrastructure.
- The EBS StorageClass uses a Retain reclaim policy.
- Recreate required Secrets when provisioning a fresh cluster.

## Project Status

Implemented:
- Kubernetes application deployment
- Terraform-provisioned AWS EKS
- CI/CD with GitHub Actions
- Trivy security scanning
- ArgoCD GitOps deployment
- Prometheus and Grafana
- FastAPI application metrics
- Grafana application dashboard
- Prometheus alert rules

Remaining:
- Alertmanager notification routing
- Full failure and recovery testing
- Final security and infrastructure review
- Project documentation across all repositories
- AWS cost review and cleanup

This is a production-style DevOps learning project, not a fully production-hardened platform.