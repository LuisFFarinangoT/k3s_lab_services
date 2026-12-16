
Install

```
cat<< EOF | helm upgrade --install traefik --create-namespace -n traefik oci://ghcr.io/traefik/helm/traefik --version 42.4.1 -f -
---
# Enable Traefik CRD, Ingress and Gateway API providers
providers:
  kubernetesCRD:
    enabled: true
  kubernetesGateway:
    enabled: true
  kubernetesIngress:
    enabled: true

# Disable the default gateway since I will create my own later
# (the chart still creates the "traefik" GatewayClass)
gateway:
  enabled: false

# Define entrypoints for HTTP and HTTPS and redirection from HTTP to HTTPS
ports:
  web:
    port: 8000
    exposedPort: 80
    http:
      redirections:
        entryPoint:
          permanent: true
          scheme: https
          to: websecure
  websecure:
    port: 8443
    exposedPort: 443
  mailhog-smtp:
    port: 1025
    exposedPort: 1025
    protocol: TCP
    expose:
      default: true
# expose traefik internal API, since it is not production I can do it
  traefik:
    expose:
      default: true

# Enables the dashboard and the API without authentication on port 8080 (lab only!)
api:
  dashboard: true
  insecure: true

# Create an IngressRoute for the dashboard
ingressRoute:
  dashboard:
    enabled: true
    matchRule: Host(\`traefik.${K8SLAB_DNSZONE}\`)
    entryPoints:
      - websecure

# General logs
log:
  level: INFO

# Access logs
accessLog:
  enabled: true
  fields:
    defaultMode: keep     # keep default fields
    headers:
      defaultMode: keep   # include request/response headers
EOF
```
Result

```
kubectl get gatewayclass traefik  
kubectl -n traefik get svc traefik 
```

![alt text](install.png)

Create a gateway 
```
cat <<EOF | kubectl apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: traefik-gateway
  namespace: traefik
  annotations:
    cert-manager.io/cluster-issuer: ca-issuer   # tell cert-manager to use my cluster issuer for TLS certs for the gateway
spec:
  gatewayClassName: traefik                     # the previously created GatewayClass
  listeners:
  - name: http
    hostname: "*.${K8SLAB_DNSZONE}"
    protocol: HTTP
    port: 8000
    allowedRoutes:
      namespaces:
        from: All
  - name: https
    hostname: "*.${K8SLAB_DNSZONE}"
    protocol: HTTPS
    port: 8443
    tls:
      mode: Terminate
      certificateRefs:
          - name: labdomain-tls
    allowedRoutes:
      namespaces:
        from: All                             # very important, otherwise no routes will be attached to the gateway from different namespaces
EOF
```

Check that the cert-manager issued the certificate:
```
kubectl -n traefik get certificates # labdomain-tls READY=True

```
![alt text](result.png)