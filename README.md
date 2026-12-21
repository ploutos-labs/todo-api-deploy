# Todo API deployment

List shared resource files in `k8s/base/kustomization.yaml`. The base is
empty, so previews produce no output until you add resources.

Each overlay sets the namespace of namespaced resources to its folder
name (`dev`, `staging`, or `prod`). Create those namespaces separately
before deploying. If you rename an overlay, update its `namespace` field.

Preview the rendered manifests locally with any of these commands.

```sh
kubectl kustomize k8s/overlays/dev
kubectl kustomize k8s/overlays/staging
kubectl kustomize k8s/overlays/prod
```
