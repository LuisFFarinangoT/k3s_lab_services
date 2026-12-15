
Running the playbook from inside the repository

https://github.com/k3s-io/k3s-ansible.git

```
ansible-playbook playbooks/site.yml -i inventory.yml
```



Check the result and make sure only openebs-hostpath is marked as default:

```
kubectl get storageclass
```
