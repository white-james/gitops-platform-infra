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
The Argo CD control plane is a separate GitOps path for managing platform applications.

The Argo configuration lives under [argo-control-plane](argo-control-plane), including:
- [argo-control-plane/root-app-of-apps.yaml](argo-control-plane/root-app-of-apps.yaml), the root Application
- [argo-control-plane/apps](argo-control-plane/apps), where child Argo Applications are defined
- [argo-control-plane/platform-apps](argo-control-plane/platform-apps), the manifests managed by the `platform-apps` Application

### Bootstrap Argo CD on a local KIND cluster

The repo must be pushed to GitHub before Argo can sync it. For the current setup, the root and child Applications use the repository's default branch (`targetRevision: HEAD`).

1. Make sure `kubectl` is pointed at the KIND cluster where Argo CD is installed:

   ```sh
   kubectl config current-context
   kubectl get namespace argocd
   ```

2. Apply the root Application once. This is the only manual bootstrap step:

   ```sh
   kubectl apply -f argo-control-plane/root-app-of-apps.yaml
   ```

3. Check that the root and child Applications become healthy and synced:

   ```sh
   kubectl -n argocd get applications
   ```

The root Application reads `argo-control-plane/apps`, which creates the `platform-apps` Application. That child syncs every Kubernetes manifest in `argo-control-plane/platform-apps`, including the ingress controller. Add the Prometheus manifests there later and push them to the tracked branch for Argo to reconcile them too.

The GitHub repository is public, so it does not need to be registered with credentials in Argo CD. For a private fork, configure repository credentials in Argo CD before applying the root Application.

## Local bootstrap infrastructure

There is also a separate [Terraform module](https://github.com/white-james/terraform-kind-gitops) that bootstraps a local Kubernetes infrastructure on my machine using KIND and installs either Argo CD or Flux, depending on the setup being tested.

This repo is mainly intended for:
- experimenting with GitOps patterns
- comparing Flux and Argo CD side by side
- testing platform app delivery in a local Kubernetes environment

## Current status
So far, the Flux path has been exercised for:
- deploying ingress infrastructure
- deploying the book-review app using Helm charts

The Argo CD path is set up to reconcile platform apps from `argo-control-plane/platform-apps`.
