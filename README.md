# GitHub SaaS - Simulated Repository

This directory simulates the **GitHub.com SaaS repository** that ArgoCD watches as its
**source of truth** during normal operations.

## Purpose

In a real-world setup, ArgoCD continuously monitors a GitHub.com repository for changes
to Kubernetes manifests. When a developer merges a pull request, ArgoCD detects the change
and automatically syncs the cluster state to match the desired state defined in the repo.

This folder acts as a local stand-in for that remote GitHub.com repository, containing
the **current production version** of the sample application manifests.

## Contents

- `manifests/deployment.yaml` - Deployment resource for the sample-app (nginx:1.25.3, v2.0.0)
- `manifests/service.yaml` - ClusterIP Service exposing the sample-app on port 80
- `manifests/configmap.yaml` - Application configuration (environment, log level, version)

## Current Version

- **App Version:** v2.0.0
- **Image:** nginx:1.25.3
- **Replicas:** 3

## Break-Glass Scenario

During the break-glass procedure, when GitHub SaaS becomes unavailable, ArgoCD can no
longer sync from this repository. The SRE team will reconfigure ArgoCD to point to the
GitHub Enterprise mirror (`github-enterprise/`) as a fallback source of truth.
