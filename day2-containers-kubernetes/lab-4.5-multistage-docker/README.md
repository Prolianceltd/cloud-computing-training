# Lab 4.5 — Multi-Stage Docker Build

**Source:** Training Manual (PTSL-CN03-0012) §4.5; Learners Guide Day 2 Labs

## Objective
Convert a single-stage Node.js Dockerfile into a multi-stage build: stage one installs dependencies and builds the app; stage two copies only the dist/ output and node_modules --production into a node:20-alpine runtime image. Compare the resulting image sizes with docker images.

## Deliverable
Before/after image size comparison.

## Notes
Starting point: `sample-app/Dockerfile.naive`.

## Status
- [ ] Starter files
- [ ] Step-by-step instructions
- [ ] Solution (in the private solutions repo)
- [ ] Dry run by a facilitator
