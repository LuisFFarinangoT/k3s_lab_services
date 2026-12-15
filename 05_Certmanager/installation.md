
**Self-signed CA**

```
export K8SLAB_DNSZONE=lfft.project.k3s
```
Version ans install  :

```
export GW_API_VERSION="v1.7.0"
kubectl apply --server-side --force-conflicts -f https://github.com/kubernetes-sigs/gateway-api/releases/download/$GW_API_VERSION/standard-install.yaml
```


Instalation file 
```
cat<< EOF | helm upgrade --install cert-manager --create-namespace -n cert-manager oci://quay.io/jetstack/charts/cert-manager --version v1.21.3 -f -
---
crds:
  enabled: true
# enable Gateway API support
config:
  gatewayAPI: 
    enabled: true
  kind: ControllerConfiguration
  apiVersion: controller.config.cert-manager.io/v1alpha1
EOF
```

Check that cert-manager is running and Gateway API support is active:

```
kubectl -n cert-manager rollout status deploy/cert-manager
kubectl -n cert-manager logs deploy/cert-manager | grep -i gateway
```

![alt text](install.png)