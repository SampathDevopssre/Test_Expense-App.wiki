# OrderHub DevOps Project

## 1. Business Problem

OrderHub is a B2B/B2C commerce platform that allows
customers to browse products and create orders.

## 2. Application Architecture

Frontend
   ↓
API
   ↓
Microservices
   ↓
Database / Cache

## 3. DevOps Architecture

Developer
   ↓
Git
   ↓
Jenkins
   ↓
Build/Test/Security
   ↓
Docker
   ↓
ECR
   ↓
Kubernetes
   ↓
Monitoring

## 4. Infrastructure

Terraform
   ↓
AWS
   ↓
VPC
   ↓
EKS
   ↓
RDS

## 5. Configuration

Ansible
   ↓
Server Configuration

Helm
   ↓
Kubernetes Configuration

## 6. Deployment

MAKE
   ↓
Deployable Artifact
   ↓
PUSH
   ↓
Wave 0
   ↓
Validation
   ↓
Wave 1
   ↓
Production

## 7. Observability

Metrics → Prometheus → Grafana
Logs → Loki
Traces → OpenTelemetry

## 8. Security

Git → Gitleaks
Image → Trivy
AWS → IAM
K8s → RBAC/NetworkPolicy

## 9. SRE

Availability
Reliability
Monitoring
Alerting
Incident Response
Rollback
Disaster Recovery


                 ┌───────────────┐
                 │   Developer   │
                 └───────┬───────┘
                         │
                         ▼
                    ┌─────────┐
                    │   Git   │
                    └────┬────┘
                         │
                         ▼
                    ┌─────────┐
                    │ Jenkins │
                    └────┬────┘
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
            Test      Security     Build
              │          │          │
              └──────────┼──────────┘
                         ▼
                       Docker
                         │
                         ▼
                        ECR
                         │
                         ▼
                       Helm
                         │
                         ▼
                    ┌─────────┐
                    │   EKS   │
                    └────┬────┘
                         │
             ┌───────────┼───────────┐
             ▼           ▼           ▼
          Catalog      Order       User
             │           │           │
             └───────────┼───────────┘
                         ▼
                     Database

Terraform ─────────► AWS Infrastructure
Ansible ───────────► Server Configuration
Prometheus ────────► Metrics
Grafana ───────────► Dashboards
Loki ──────────────► Logs