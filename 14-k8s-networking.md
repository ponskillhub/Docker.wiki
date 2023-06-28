# Load balancer

Load balancer has a outside ip address and also distributes the load. you can overlap it with a cloud load balancer
type: ClusterIP has an inernal load balancer. But not an outside facing ip address.
```
apiVersion: v1
kind: Service
metadata:
  name: users-service
spec:
  selector:
    app: users
  type: LoadBalancer
  ports:
    - protocol: TCP
      port: 8080
      target Port: 8080
```

# container to container communication withing a pod - use localhost

# auto generated env variable

```
process.env.AUTH_SERVICE_SERVICE_HOST
```

# DNS

```
PS C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker\14 k8s networking\kub-network-03-pod-internal\kubernetes> kubectl get namespaces
NAME                   STATUS   AGE
default                Active   6d18h
kube-node-lease        Active   6d18h
kube-public            Active   6d18h
kube-system            Active   6d18h
kubernetes-dashboard   Active   6d18h
```

in userdeployment.yaml

```
container:

 env:
  - name: AUTH_PROCESS
    value: "auth-service.default"
```

```