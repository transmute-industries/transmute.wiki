

```
#login to the azure cli
az login

# This sets the kube config needed by kubectl
az aks get-credentials --resource-group  RESOURCE_GROUP_NAME --name CLUSTER_NAME

# Test to make sure everything is working
kubectl get pods
```