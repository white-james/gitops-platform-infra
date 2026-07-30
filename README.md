# gitops-platform-infra

This repository is a small GitOps playground for managing Kubernetes platform infrastructure with two different control planes:

- Flux CD under [flux-control-plane](flux-control-plane)
- Argo CD under [argo-control-plane](argo-control-plane)

The goal is to keep platform-level configuration in Git and let a cluster reconcile it automatically. The repo currently contains infrastructure and application delivery examples for a local KIND-based environment.

## What is in this repo?

### Flux-based setup
The Flux control plane is used for deploying platform components and application resources from Git.

Current examples include:
- ingress controller deployment
- book-review application deployment via Helm charts
- cluster-level Flux bootstrap configuration for a local cluster

The Flux configuration lives under [flux-control-plane](flux-control-plane), including:
- [flux-control-plane/clusters/my-local-cluster](flux-control-plane/clusters/my-local-cluster) for cluster-specific reconciliation
- [flux-control-plane/platform-apps](flux-control-plane/platform-apps) for shared platform applications

### Argo CD setup
The Argo CD control plane is set up as a separate GitOps path for future platform testing.

The Argo configuration lives under [argo-control-plane](argo-control-plane), including:
- [argo-control-plane/root-app-of-apps.yaml](argo-control-plane/root-app-of-apps.yaml) for a root application that can manage additional applications
- [argo-control-plane/platform-apps](argo-control-plane/platform-apps) for platform application definitions

## Local bootstrap
There is also a separate [Terraform module](https://github.com/white-james/terraform-kind-gitops) that bootstraps a local Kubernetes infrastructure on my machine using KIND and installs either Argo CD or Flux, depending on the setup being tested.

This repo is mainly intended for:
- experimenting with GitOps patterns
- comparing Flux and Argo CD side by side
- testing platform app delivery in a local Kubernetes environment

## Current status
So far, the Flux path has been exercised for:
- deploying ingress infrastructure
- deploying the book-review app using Helm charts

The Argo CD path is planned for testing next.
