# Capstone brief (Manual §14.1–14.7)

## Minimum deliverables (§14.1)

| Area | Requirement |
|---|---|
| Infrastructure as Code | VPC/VNet, subnets, EKS/AKS cluster, database provisioned via Terraform, stored in Git |
| Containerization | Application tier as a Docker image from a hardened, minimal Dockerfile, pushed to a private registry (ECR/ACR) |
| Orchestration | Deployed via a Helm chart with Deployment, Service, Ingress, ConfigMap and resource limits |
| CI/CD | Jenkins or GitHub Actions; builds, tests, scans and deploys on every push to main; at least a rolling update |
| Monitoring | Prometheus + Grafana dashboard with request rate, error rate and latency (RED) |
| Security | Trivy/Grype in the pipeline; secrets in Kubernetes Secrets or a secrets manager, never hard-coded; least-privilege IAM |

## Implementation path (§14.3)

1. **Git** — repository with branch protection and a README documenting the architecture.
2. **Terraform** — modules for the VPC, managed Kubernetes cluster and managed database.
3. **Docker** — hardened Dockerfile per tier; verify locally with Docker Compose.
4. **Kubernetes** — Helm chart with Ingress, ConfigMaps and Secrets.
5. **Jenkins/GitHub Actions** — automate steps 3–4 on every push, with a vulnerability-scan gate.
6. **Grafana** — instrument the app, deploy Prometheus/Grafana, build the dashboard.

Start with a two-hour architecture design session (§14.2). Rotate roles across infrastructure,
application/CI-CD and observability/security.

## Final demo (§14.4)
10-minute live demo pushing a real change from commit to a running, monitored deployment, then 5 minutes of questions.

## Rubric (§14.5)

| Dimension | Weight |
|---|---|
| Architecture Soundness | 30% |
| Security Practices | 25% |
| Automation Completeness | 25% |
| Communication & Trade-offs | 20% |

A database password committed to a manifest is a hard rubric failure (§14.6).

## Stretch goals (§14.7) — pick one
- Service mesh sidecar enforcing mTLS between tiers
- Canary deployment with automated rollback tied to error-rate alerts
- Chaos experiment
