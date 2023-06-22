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

## service

