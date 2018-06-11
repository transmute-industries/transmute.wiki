### Login to the azure cli

```
az login
```

### Setup kubectl for an azure cluster

```
az aks get-credentials --resource-group  RESOURCE_GROUP_NAME --name CLUSTER_NAME
```

### Get cluster pods
```
kubectl get pods
```

### Ganache

Get the addresses and private keys for ganache running in k8s
```
kubectl logs $(kubectl get pods|grep ganache | awk '{print $1}') | head -50
```

