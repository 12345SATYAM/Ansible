# data-sync Helm Chart

This chart deploys the BrightEdge `data-sync` FastAPI service.

## Resources

The chart creates:

- Deployment
- Service
- ConfigMap
- Secret
- HorizontalPodAutoscaler
- PodDisruptionBudget
- ServiceMonitor

---

## Default Installation

```bash
helm upgrade --install data-sync \
  . \
  --namespace data-sync \
  --create-namespace

#validate helm chat
/Ansible/helm/charts/data-sync  
helm lint .

#check for checksum
helm template data-sync . \
  -f values.yaml \
  -f values.production.yaml > rendered-production.yaml

grep -A8 -B5 "checksum/secret" rendered-production.yaml

#generate the Kustomize base:
got to root /Ansible

helm template data-sync helm/charts/data-sync \
  -f helm/charts/data-sync/values.yaml \
  -f helm/charts/data-sync/values.production.yaml \
  > standard/datasync/production/base.yaml

#final production manifest should include all seven required Kubernetes resources plus the checksum annotation and topology spread constraint
cd standard/datasync/production
kubectl kustomize . > rendered-kustomize.yaml  

