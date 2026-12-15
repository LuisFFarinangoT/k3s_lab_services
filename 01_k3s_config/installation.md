
Install repo from helm
```
helm repo add openebs https://openebs.github.io/openebs
```
Chose folder to save data 

```
mkdir -p VMs/openebs/local
export VOLUME_DIR="$HOME/VMs/openebs/local"
```

Install 

```
cat <<EOF | helm install --create-namespace -n openebs openebs openebs/openebs -f -
zfs-localpv:
  enabled: false

lvm-localpv:
  enabled: false

mayastor:
  enabled: false

localpv-provisioner:
  localpv:
    basePath: "${VOLUME_DIR}"

engines:
  local:
    lvm:
      enabled: false
    zfs:
      enabled: false
  replicated:
    mayastor:
      enabled: false

loki:
  enabled: false
EOF
```
Set up as default storageclass

```
# set openEBS as default
kubectl patch storageclass openebs-hostpath -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
# change host-path to non-default
kubectl annotate storageclass local-path storageclass.kubernetes.io/is-default-class-
```



Check the result and make sure only openebs-hostpath is marked as default:

```
kubectl get storageclass
```


![Alt text](obs.png)