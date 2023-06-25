# kubectl

```
kubectl is a tool to sent commands to the cluster
ex) a new deployment
```

# minikube

```
to set up the dummy cluster locally we can use minikube
```

# install kubectl

```
choco install kubernetes-cli
```

# install minikube

```
choco install minikube
```

### create the cluster

```
minikube start --driver=docker
```

```
the above command will create a new vm using virtualbox in which we can create the cluster
```

### check if cluster created sucessfully

```
C:\Users\Ponjagannath.T>minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

### open the kubernetes dashboard in browser

```
minikube dashboard
```

```
press cntl + c 2 times to close the dashboard
```

# k8s objects

## pod
``` 
pod runs one or more containers
```

## deployment

```
control multiple pods
```

```
C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker>kubectl create deployment first-app --image=ponjagannath/kub-first-app
deployment.apps/first-app created

C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker>kubectl get deployments
NAME        READY   UP-TO-DATE   AVAILABLE   AGE     
first-app   0/1     1            0           12s     

C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker>kubectl get pods
NAME                        READY   STATUS    RESTARTS   AGE
first-app-d68569d7c-cwcmv   1/1     Running   0          23s

C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker>kubectl get deployments
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
first-app   1/1     1            1           92s
```

## service

```
exposes pods to other pods in the cluster or externally.
pods have an internal ip by default 
   - internal ip address cant be accessed from outside
   - it changes when the pod is replaced.
service group pods with shared ip
service can allow external access to pods.

--type=ClusterIP is the default; pods can be reached from inside the cluster
--type=NodePort ; pods can be reached using the ip address of the node. this ip can be accessed from outside
--type=LoadBalancer ; 
```

```
C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker>kubectl get services                                 
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE  
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   3d18h
```

```
C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker>kubectl expose deployment first-app --type=LoadBalancer --port=8080
service/first-app exposed
```

```
C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker>kubectl get services
NAME         TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE  
first-app    LoadBalancer   10.106.129.232   <pending>     8080:31060/TCP   45s  
kubernetes   ClusterIP      10.96.0.1        <none>        443/TCP          3d18h
```

```
C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker>minikube service first-app
|-----------|-----------|-------------|---------------------------|
| NAMESPACE |   NAME    | TARGET PORT |            URL            |
|-----------|-----------|-------------|---------------------------|
| default   | first-app |        8080 | http://192.168.49.2:31060 |
|-----------|-----------|-------------|---------------------------|
🏃  Starting tunnel for service first-app.
|-----------|-----------|-------------|------------------------|
| NAMESPACE |   NAME    | TARGET PORT |          URL           |
|-----------|-----------|-------------|------------------------|
| default   | first-app |             | http://127.0.0.1:53152 |
|-----------|-----------|-------------|------------------------|
🎉  Opening service default/first-app in default browser...
❗  Because you are using a Docker driver on windows, the terminal needs to be open to run it.
```
### restarting container

```
deployment will restart a pod, if the container crashes)
```

### scaling

```
C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker>kubectl scale deployment/first-app --replicas=3
deployment.apps/first-app scaled

C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker>kubectl  get deployments        
NAME        READY   UP-TO-DATE   AVAILABLE   AGE     
first-app   3/3     3            3           11h  
```

### scale down

```
kubectl scale deployment/first-app --replicas=1
```

### updating deployment

```
kubectl set image deployment/first-app kub-first-app=ponjagannath/kub-first-app
```

```
PS C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker> kubectl rollout status deployment/first-app
Waiting for deployment "first-app" rollout to finish: 1 out of 3 new replicas have been updated...
```

```
PS C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker> kubectl rollout history deployment/first-app
deployment.apps/first-app 
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

```
kubectl rollout undo deployment/first-app --to-revision=1
```

# Delete service

```
PS C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker> kubectl delete service first-app
service "first-app" deleted
```

# Delete deployment

```
PS C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker> kubectl delete deployment first-app
deployment.apps "first-app" deleted
```

# imperative vs declarative

# configuration file

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: second-app-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: second-app
  template:
    metadata:
      labels:
        app: second-app
    spec:
      containers:
        - name: second-node
          image: ponjagannath/kub-first-app:2
```
```
kubectl apply -f=deployment.yaml
```

# selectors and labels

# service yaml file

```
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: second-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
  type: LoadBalancer

```

```
C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker\12 k8s core concepts\kub-action-01-starting-setup>kubectl apply -f service.yaml
service/backend created
```

```
C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker\12 k8s core concepts\kub-action-01-starting-setup>kubectl get services
NAME         TYPE           CLUSTER-IP    EXTERNAL-IP   PORT(S)        AGE
backend      LoadBalancer   10.96.2.193   <pending>     80:31303/TCP   69s
kubernetes   ClusterIP      10.96.0.1     <none>        443/TCP        4d7h
```

```
C:\Users\Ponjagannath.T\Documents\ponskillhub\Docker\12 k8s core concepts\kub-action-01-starting-setup>minikube service backend
|-----------|---------|-------------|---------------------------|
| NAMESPACE |  NAME   | TARGET PORT |            URL            |
|-----------|---------|-------------|---------------------------|
| default   | backend |          80 | http://192.168.49.2:31303 |
|-----------|---------|-------------|---------------------------|
🏃  Starting tunnel for service backend.
|-----------|---------|-------------|------------------------|
| NAMESPACE |  NAME   | TARGET PORT |          URL           |
|-----------|---------|-------------|------------------------|
| default   | backend |             | http://127.0.0.1:53321 |
|-----------|---------|-------------|------------------------|
```

# updating and deleting resources

```
make changes in the configuration file and reapply it - this will update the deployment
```

```
kubectl delete -f=deployment.yaml, service.yaml
```

# single file for service and deployment

```
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: second-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
  type: LoadBalancer
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: second-app-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: second-app
  template:
    metadata:
      labels:
        app: second-app
    spec:
      containers:
        - name: second-node
          image: ponjagannath/kub-first-app:2
```

# livenessProbe

```
```