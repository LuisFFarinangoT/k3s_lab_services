
Install the Cilium CLI and Cilium at master node :

```
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
if [ "$(uname -m)" = "aarch64" ]; then CLI_ARCH=arm64; fi
curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
mkdir -p $HOME/bin
tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz $HOME/bin
rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}

cilium install \
  --set=ipam.operator.clusterPoolIPv4PodCIDRList="10.42.0.0/16" \
  --set=kubeProxyReplacement=true \
  --set=k8sServiceHost=127.0.0.1 \
  --set=k8sServicePort=6443 \
  --set=routingMode=tunnel \
  --set=tunnelProtocol=vxlan \
  --set=devices=end0

cilium status --wait
```


Installa Cilium  with helm 
```
helm repo add cilium https://helm.cilium.io/
helm repo update
helm install cilium cilium/cilium
helm upgrade cilium cilium/cilium
Update Cilium wiht specific par
```

Update Cilium  

```
helm upgrade cilium cilium/cilium --version 1.19.2 \
   --namespace kube-system \
   --reuse-values \
   --set externalTrafficPolicy=Cluster \
   --set internalTrafficPolicy=Cluster \
   --set kubeProxyReplacement=true \
   --set k8sServiceHost=192.168.1.58 \
   --set k8sServicePort=6443 \
   --set envoy.enabled=true \
   --set l2announcements.enabled=true \
   --set l2announcements.leaseDuration=3s \
   --set l2announcements.leaseRenewDeadline=1s \
   --set l2announcements.leaseRetryPeriod=200ms \
   --set lbipam.enabled=true \
   --set policyEnforcementMode=never \
   ## --set policyEnforcementMode=default
```

Check instalation 

```
kubectl -n kube-system exec ds/cilium -c cilium-agent -- cilium-dbg status --verbose | grep -A1 'Devices:'

```


![alt text](install.png)