# DevOps GitOps Exam

Практическая работа №16: Terraform, Kubernetes, Argo CD,
Prometheus и Grafana.

## Infrastructure

GitHub repository is managed by Terraform in the
terraform-github-exam project.

## Kubernetes

The application is deployed to the devops16 namespace
using Argo CD.

## Application

- Name: exam-web
- Kind: Deployment
- Replicas: 2
- Image: nginx:1.31.10-alpine
- Service: ClusterIP
- Port: 80

## GitOps

Argo CD monitors the main branch and the k8s directory.
Automated sync and self-healing are enabled.

## Monitoring

Prometheus and Grafana configuration will be added
to the monitoring directory.
