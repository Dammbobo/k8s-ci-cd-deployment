# CI/CD Deployment to Kubernetes

This repository demonstrates how a CI/CD pipeline can build a Docker image
and deploy Kubernetes manifests using GitHub Actions.

## Why this project
Modern DevOps workflows automate application delivery from code commit
to Kubernetes deployment. This project shows how those steps fit together.

## Pipeline overview
1. Code is pushed to the main branch
2. GitHub Actions builds a Docker image
3. Kubernetes manifests are applied (dry run)

## Technologies used
- Docker
- GitHub Actions
- Kubernetes

## Notes
This project focuses on pipeline structure and deployment flow.
No live Kubernetes cluster is required.
