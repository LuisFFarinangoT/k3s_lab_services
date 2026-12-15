
Cilium LoadBalancer IPAM yaml ip-pool.yaml :

```
# ip-pool.yaml
apiVersion: "cilium.io/v2"
kind: CiliumLoadBalancerIPPool
metadata:
  name: "ip-poll-for-all-svc"
spec:
  blocks:
    #- cidr: "192.168.1.0/26"
    - start: "192.168.1.35"
      stop: "192.168.1.45"
```


Apply config
```
kubectl apply -f ip-pool.yaml
```

Validate new IP pool 

```
 kubectl describe ciliumloadbalancerippools
```

![alt text](ld.png)