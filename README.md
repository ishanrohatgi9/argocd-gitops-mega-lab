# Argo CD GitOps — TaskFlow on Amazon EKS

**By Ishan Rohatgi** · [Portfolio](https://ishanrohatgi9.github.io/) · [LinkedIn](https://www.linkedin.com/in/ishanrohatgi9)

A hands-on GitOps project deploying **TaskFlow**, a three-tier application (nginx frontend, FastAPI backend, Postgres), on Amazon EKS with Argo CD. Production changes are made through Git: Argo CD continuously reconciles the cluster with the desired state in this repository.

## What I built and completed

### Lab 0 — EKS cluster setup
- Provisioned an Amazon EKS cluster with `eksctl` (smaller node sizing for cost control)
- Configured gp3 storage class for persistent workloads

### Lab 1 — GitOps foundations
- Built and published my own TaskFlow container images through CI
- Installed Argo CD and created the first Application
- Changed production through Git: scaled the API to 3 replicas and updated the banner message via manifests

### Lab 2 — Self-healing cluster
- Managed the TaskFlow Application itself as code
- Enabled **automated sync** so Git changes roll out without manual intervention
- Enabled **self-heal** so manual drift in the cluster is automatically reverted to the Git state
- Released version 1.2.0 through a Git commit

## Repository layout

```text
LAB_0/       EKS cluster setup (eksctl config, storage class)
LAB_1/       GitOps foundations: Kubernetes manifests, Argo CD Application
LAB_2/       Self-healing cluster: automated sync, self-heal, prune
app/         TaskFlow source (frontend, API) and Dockerfiles
.github/     Image build pipeline
diagrams/    Architecture diagrams (Excalidraw)
```

## Skills demonstrated

Argo CD · GitOps · Kubernetes · Amazon EKS · Docker · CI/CD · GitHub Actions · kubectl · YAML

## Status

Labs 0–2 completed. Next: App-of-Apps cluster bootstrap.

---
*Based on the Argo CD GitOps Mega Lab curriculum by Rahul Chaubey; implementation, cluster, images and commits are mine.*
