
**Self-signed CA**

```
export CA_CN="ca.${K8SLAB_DNSZONE}" 
```
Create the CA conf :

```
cat << EOF > /tmp/ca.conf
[req]
distinguished_name=req
[ext]
keyUsage=critical,keyCertSign,cRLSign
basicConstraints=critical,CA:true,pathlen:1
subjectAltName=DNS:${CA_CN}
EOF
```


Create CA key and cert
```

mkdir -p /tmp/cert-manager
openssl req -x509 -newkey rsa:4096 -sha256 -days 365 -nodes \
 -keyout /tmp/cert-manager/${CA_CN}.key -out /tmp/cert-manager/${CA_CN}.cer \
 -subj /O=MyOrg/OU=IT/CN=${CA_CN} \
 -extensions ext \
 -config /tmp/ca.conf

```

Create CA secret


```
kubectl -n cert-manager create secret tls internal-ca --key /tmp/cert-manager/${CA_CN}.key --cert /tmp/cert-manager/${CA_CN}.cer
```


Create cluster issuer

```
cat <<EOF | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: ca-issuer
  namespace: cert-manager
spec:
  ca:
    secretName: internal-ca
EOF
```

![alt text](install.png)