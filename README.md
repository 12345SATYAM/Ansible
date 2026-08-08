# BrightEdge DevOps Engineering Candidate Assignment

## Data Sync Kubernetes Deployment

This repository contains a production-oriented Kubernetes deployment for the
`data-sync` FastAPI microservice.

The implementation uses:

- Helm
- Kubernetes
- Kustomize
- Prometheus Operator
- Horizontal Pod Autoscaler
- PodDisruptionBudget
- GKE topology spreading
- Kubernetes health probes
- ConfigMap
- Secret
- Resource requests and limits

---

## Repository Structure

```text
helm/charts/data-sync/
    Chart.yaml
    values.yaml
    values.staging.yaml
    values.production.yaml
    templates/
        deployment.yaml
        service.yaml
        configmap.yaml
        secret.yaml
        hpa.yaml
        pdb.yaml
        servicemonitor.yaml
        _helpers.tpl

standard/datasync/production/
    kustomization.yaml
    deployment-patch.yaml

ARCHITECTURE.md
DECISIONS.md