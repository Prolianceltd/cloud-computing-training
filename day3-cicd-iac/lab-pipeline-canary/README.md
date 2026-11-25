# CI/CD Pipeline with a Canary Gate

**Source:** Learners Guide Day 3 Labs; Training Manual (PTSL-CN03-0012) §8.5, §8.8

## Objective
Build a pipeline that builds, tests, scans, and deploys with a canary stage before full rollout.

## Deliverable
A working pipeline run from commit to canary.

## Notes
Stage order from Manual §8.8: build → unit tests → package (container image) → vulnerability scan → staging + integration tests → canary → 100%. A failure at any gate stops the pipeline.

Provided in two flavours (capstone allows "Jenkins or GitHub Actions"): `github-actions.yml` and `Jenkinsfile`. Uses the IAM policy from `day1-cloud-foundations/lab-iam-least-privilege`.

## Status
- [ ] Starter files
- [ ] Step-by-step instructions
- [ ] Solution (in the private solutions repo)
- [ ] Dry run by a facilitator
