# Cloud Computing & DevOps — Training Labs

Course PTSL-CN03-0012. Hands-on material for the five-day programme. The PDFs
(Training Manual, Learners Guide, Assessment Workbook, Software Installation
Checklist) are the source of truth; every lab README cites the section it comes from.

## Course map

| Day | Module | Lab | Folder |
|---|---|---|---|
| 1 | 2.0 Core Cloud Services | Lab 2.1 EC2 Auto Scaling | `day1-cloud-foundations/lab-2.1-ec2-autoscaling` |
| 1 | 2.0 Core Cloud Services | Lab 2.5 Serverless Thumbnail | `day1-cloud-foundations/lab-2.5-lambda-thumbnail` |
| 1 | 3.0 Identity, Security & Cost | Least-Privilege IAM Policy | `day1-cloud-foundations/lab-iam-least-privilege` |
| 2 | 4.0 Docker | Lab 4.5 Multi-Stage Docker Build | `day2-containers-kubernetes/lab-4.5-multistage-docker` |
| 2 | 5.0 Kubernetes | Deployment & Probes | `day2-containers-kubernetes/lab-probes` |
| 2 | 6.0 Managed K8s & Helm | Lab 6.3 Helm Install, Upgrade, Rollback | `day2-containers-kubernetes/lab-6.3-helm` |
| 3 | 7.0 Version Control | Lab 7.4 Pull Request Review | `day3-cicd-iac/lab-7.4-pr-review` (+ separate `pr-practice` repo) |
| 3 | 8.0 CI/CD | CI/CD Pipeline with a Canary Gate | `day3-cicd-iac/lab-pipeline-canary` |
| 3 | 9.0 Terraform | Provision a VPC with Terraform | `day3-cicd-iac/lab-terraform-vpc` |
| 3 | 9.7 Drift | Workbook Exercise Three demo (PayFlow) | `day3-cicd-iac/demo-drift-payflow` |
| 4 | 11.0 DevSecOps | Lab 11.5 SBOM Generation & Scan | `day4-observability-security-sre/lab-11.5-sbom` |
| 4 | 10.0 Observability | RED Dashboard in Grafana | `day4-observability-security-sre/lab-red-dashboard` |
| 4 | 12.0 SRE | Controlled Chaos Experiment | `day4-observability-security-sre/lab-chaos` |
| 5 | 13.0 Culture | Lab 13.5 Transformation Roadmap | Paper exercise — no folder |
| 5 | 14.0 Capstone | Deploy a 3-Tier Web App to the Cloud | `day5-capstone` |

## Guided tours (CodeTour)

Open this folder in VS Code and accept the prompt to install the recommended
**CodeTour** extension (`vsls-contrib.codetour`), then run **CodeTour: Start Tour** from the
Command Palette to begin **0 · Course overview**. Each day has its own tour in the CodeTour
panel of the Explorer. Tour files live in `.tours/`.

## Layout

- `setup/` — participant machine checks against the Software Installation Checklist.
- `sample-app/` — one 3-tier Node.js app reused from Day 2 through the capstone.
- `dayN-*/` — one folder per lab.
- `day5-capstone/template/` — copied into each team's own repo (GitHub template repo).

## Related repos (not in this repo)

- `pr-practice` — shared repo with branch protection for Lab 7.4.
- `cloud-devops-training-solutions` — private: lab solutions and the capstone reference implementation.

## Cloud

AWS is the primary platform ("Install AWS CLI for the supplied labs" — Installation
Checklist). Azure CLI is only needed for optional Azure/AKS variants.
