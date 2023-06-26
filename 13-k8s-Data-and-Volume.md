# state

```
state is data created and used by your application which must not be lost
```

# volumes

```
k8s can mount volumes
volumes lifetime depends on the pods lifetime
```

# emptyDir

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: story
spec:
  replicas: 1
  selector:
    matchLabels:
      app: story
  template:
    metadata:
      labels:
        app: story
    spec:
      containers:
        - name: story
          image: ponjagannath/kub-data-demo
          volumeMounts:
            - mountPath: /app/story # This is the path inside the container
              name: story-volume
      volumes:
        - name: story-volume
          emptyDir: {}

```
