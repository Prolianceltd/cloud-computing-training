# Lab 6.3 — Helm Install, Upgrade, Rollback

**Source:** Training Manual (PTSL-CN03-0012) §6.3; Learners Guide Day 2 Labs

## Objective
Add the Bitnami chart repository, install the 'nginx' chart into a new namespace with a custom values.yaml overriding replicaCount to 3, then perform a helm upgrade changing the image tag, and finally practice a helm rollback to the previous release.

## Deliverable
A working release with rollback demonstrated.

## Notes
Facilitator check: Bitnami restricted its free image catalog in 2025 — confirm the chart installs before class. Fallback: run the same steps against `sample-app/chart`.

## Status
- [ ] Starter files
- [ ] Step-by-step instructions
- [ ] Solution (in the private solutions repo)
- [ ] Dry run by a facilitator
