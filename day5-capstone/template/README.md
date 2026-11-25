# <Team name> — Capstone

## Architecture
<!-- Diagram + description of VPC layout, Kubernetes objects and CI/CD flow (Manual §14.2, §14.3 Step 1) -->

## Layout
- `infra/` — Terraform: VPC, EKS, managed database, ECR
- `app/` — application tiers + Dockerfiles + docker-compose.yml
- `chart/` — Helm chart
- `.github/workflows/` — pipeline (or `Jenkinsfile`)

## Rubric self-check (§14.5)
- [ ] Architecture soundness
- [ ] Security: least-privilege IAM, no secrets in Git, scanning in pipeline
- [ ] Automation: push → running, monitored deployment with no manual steps
- [ ] Can explain trade-offs and what we'd do differently
