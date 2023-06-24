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
exposes pods to the cluster or externally.
pods have an internal ip by default - it changes when the pod is replaced.
service group pods with shared ip
service can allow external access to pods.
```

