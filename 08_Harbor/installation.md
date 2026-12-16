Set the Harbor hostname and generate the secrets:

```
export K8SLAB_DNSZONE=lfft.project.k3s
export HARBOR_HOST="harbor.${K8SLAB_DNSZONE}"
export HARBOR_ADMIN_PWD=$(LC_ALL=C tr -dc A-Za-z0-9 </dev/urandom | head -c 20)
export HARBOR_SECRET_KEY=$(LC_ALL=C tr -dc A-Za-z0-9 </dev/urandom | head -c 16)   # must be exactly 16 chars

kubectl create ns harbor
kubectl -n harbor create secret generic harbor-admin --from-literal=HARBOR_ADMIN_PASSWORD=${HARBOR_ADMIN_PWD}
kubectl -n harbor create secret generic harbor-secretkey --from-literal=secretKey=${HARBOR_SECRET_KEY}


```

Install Harbor
```
helm repo add harbor https://helm.goharbor.io
helm repo update harbor

cat <<EOF | helm upgrade --install harbor harbor/harbor --version 1.19.4 -n harbor -f -
expose:
  type: route            # the chart creates the HTTPRoute, no internal nginx
  tls:
    enabled: false       # TLS is terminated by the Traefik Gateway
  route:
    parentRefs:
      - name: traefik-gateway
        namespace: traefik
        sectionName: https
    hosts:
      - ${HARBOR_HOST}

externalURL: https://$HARBOR_HOST   # no braces: zsh url-quote-magic would escape them on paste

existingSecretAdminPassword: harbor-admin
existingSecretAdminPasswordKey: HARBOR_ADMIN_PASSWORD
existingSecretSecretKey: harbor-secretkey

persistence:
  enabled: true
  resourcePolicy: keep
  persistentVolumeClaim:
    registry:
      storageClass: openebs-hostpath
      size: 20Gi
    jobservice:
      jobLog:
        storageClass: openebs-hostpath
        size: 1Gi
    database:
      storageClass: openebs-hostpath
      size: 2Gi
    redis:
      storageClass: openebs-hostpath
      size: 1Gi

trivy:
  enabled: false
EOF
```




Harbor is ready and check the route:
```
ubectl -n harbor rollout status sts/harbor-database
kubectl -n harbor rollout status deploy/harbor-core
kubectl -n harbor rollout status deploy/harbor-portal
kubectl -n harbor rollout status deploy/harbor-registry
kubectl -n harbor get httproute harbor-route
```


Open Harbor and log in:
```
echo "https://${HARBOR_HOST}"
# user: admin
# password:
echo ${HARBOR_ADMIN_PWD}
# or later from the secret:
kubectl -n harbor get secret harbor-admin -o jsonpath='{.data.HARBOR_ADMIN_PASSWORD}' | base64 -d; echo
```

![alt text](result.png)