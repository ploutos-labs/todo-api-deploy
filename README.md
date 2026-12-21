# Todo API deployment

This repository reserves a Kustomize layout for the Todo API. It contains
only directory placeholders and this guide.

- Put shared Kubernetes resources in `k8s/base/` and list them in its `kustomization.yaml`.
- Use `k8s/overlays/dev/` and `k8s/overlays/prod/` for environment-specific changes.
  In each overlay's `kustomization.yaml`, include `../../base` under `resources`.

After adding the manifests and Kustomize files, preview each environment
from the repository root without changing a cluster.

```sh
kubectl kustomize k8s/overlays/dev
kubectl kustomize k8s/overlays/prod
```
